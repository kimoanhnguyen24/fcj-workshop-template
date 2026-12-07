# Hệ thống phân tích review khách hàng cho shop thương mại điện tử nhỏ

> Giúp chủ shop phát hiện sớm review tiêu cực và theo dõi xu hướng cảm xúc.
>
> Chú thích: các mục đánh dấu **🆕 Bổ sung** là phần được thêm vào so với kế hoạch gốc để đáp ứng tiêu chí *Contribution & Reflection*.

---

## Chi tiết từng bước

### Bước 0: Chuẩn bị

- Cài Python 3.12, Git, AWS CLI v2, SAM CLI. Bật MFA cho root, dùng IAM user hoặc Identity Center để làm việc.
- Chọn region `ap-southeast-1` và kiểm tra Comprehend có sẵn.
- Tạo AWS Budget (ví dụ 10 USD/tháng, cảnh báo 50% và 80%).
- Viết problem statement ngắn và tiêu chí thành công đo được, ví dụ:
  - `/analyze` phản hồi dưới 2 giây.
  - Xử lý CSV 1.000 review dưới 1 phút.
  - Có email cảnh báo khi tỉ lệ review tiêu cực vượt ngưỡng.
  - Chi phí vận hành dưới X USD/tháng.
- Tạo repo, `.gitignore`, `docs/troubleshooting-log.md`, bật quét secret (gitleaks).

**🆕 Bổ sung:**

- **Chốt phạm vi ngôn ngữ.** Amazon Comprehend không hỗ trợ sentiment cho tiếng Việt (cần kiểm tra lại tài liệu hiện hành). Chọn một trong hai hướng và ghi vào problem statement:
  - Giới hạn phạm vi ở review tiếng Anh; hoặc
  - Thêm bước dịch bằng Amazon Translate trước khi gọi Comprehend (ghi rõ ảnh hưởng đến độ chính xác, chi phí, latency).
- **Nguyên tắc IaC:** toàn bộ hạ tầng (DynamoDB, Cognito, API Gateway, SQS, alarm, dashboard, CloudFront...) khai báo trong `template.yaml`, hạn chế tạo tay trên Console. Chỗ nào buộc phải làm tay thì ghi lại trong log.
- **Nguyên tắc ghi log:** cuối mỗi bước dành 5 phút cập nhật `docs/troubleshooting-log.md` theo mẫu ở Phụ lục A.
- Tạo sẵn khung báo cáo và bảng "Lab cơ bản → Tôi mở rộng" (Phụ lục B), cập nhật dần sau mỗi bước.

---

### Bước 1: Backend lõi

- DynamoDB: khóa chính `id`, thêm trường `product_id`, `sentiment`, `scores`, `created_at`, `expires_at` (TTL).
- Thêm hai GSI: `product_id + created_at` (xem theo sản phẩm) và `sentiment + created_at` (lấy nhanh review tiêu cực).
- Lambda `analyze` gọi `DetectSentiment`, ghi DynamoDB, ghi log JSON có cấu trúc.
- Kiểm tra bằng curl, xem dữ liệu trong DynamoDB và log trong CloudWatch.
- Phần code Bước 1 trước đây vẫn dùng được, chỉ cần thêm `product_id` và hai GSI.

**🆕 Bổ sung:**

- Định nghĩa bảng, GSI, TTL, Lambda và IAM role trong `template.yaml`; IAM policy chỉ cấp đúng quyền cần thiết (`comprehend:DetectSentiment`, `dynamodb:PutItem` trên đúng bảng...), không dùng `*`.
- Không hard-code credentials; dùng IAM role của Lambda.

---

### Bước 2: Cognito + throttling

- User Pool, App Client, Authorizer cho API Gateway.
- Usage plan hoặc throttling ở stage để chống lạm dụng và tốn tiền Comprehend.
- Test: gọi không token trả 401, có token trả 200.

---

### Bước 3: Batch pipeline

- API `/upload-url` trả presigned URL để upload CSV lên S3 (Block Public Access, SSE).
- S3 Event gửi vào SQS, có DLQ (`maxReceiveCount` 3).
- Lambda batch đọc CSV, kiểm tra từng dòng, gọi `BatchDetectSentiment` (tối đa 25 văn bản mỗi lần), ghi DynamoDB bằng batch write.
- Xử lý idempotent (chạy lại không tạo trùng) và bỏ qua dòng lỗi, ghi log dòng lỗi.
- Test bằng CSV mẫu đúng, CSV thiếu cột, text rỗng, text quá 5.000 byte.

---

### Bước 4: API đọc dữ liệu

- `GET /reviews?sentiment=NEGATIVE&product_id=...`
- `GET /stats/products` (số review và tỉ lệ cảm xúc theo sản phẩm)
- `GET /stats/trend?days=30` (xu hướng theo ngày)
- Gợi ý: gom thống kê bằng query GSI. Với quy mô lab thì không cần Athena hay QuickSight.

**🆕 Bổ sung:**

- Ghi vào mục **Hạn chế** của báo cáo: gom thống kê bằng query GSI sẽ chậm khi dữ liệu lớn. Hướng cải tiến: lưu bản tổng hợp sẵn theo ngày/sản phẩm bằng DynamoDB Streams + Lambda.

---

### Bước 5: Frontend

- Web tĩnh (HTML/JS thuần hoặc React) gồm: đăng nhập, form nhập review, upload CSV, bảng review tiêu cực, biểu đồ theo sản phẩm và xu hướng (Chart.js).
- Lên S3 (private), phục vụ qua CloudFront với OAC.
- Đổi CORS từ `*` sang domain CloudFront.

---

### Bước 6: Giám sát và cảnh báo (điểm nhấn của đề tài)

- Metric tùy chỉnh bằng CloudWatch EMF: `ReviewsAnalyzed`, `NegativeReviews`, `AnalyzeLatency`.
- Alarm:
  - Lambda errors và throttles.
  - API Gateway 5xx và latency.
  - DLQ có message (`ApproximateNumberOfMessagesVisible > 0`).
  - Tỉ lệ review tiêu cực vượt ngưỡng (metric math = Negative / Total).
  - Chi phí vượt ngưỡng (Budget).
- Tất cả gửi về SNS email. Thêm một CloudWatch Dashboard tổng hợp.
- Đặt log retention 7-14 ngày. Bật CloudTrail.
- Có thể thêm cảnh báo tức thời cho từng review rất tiêu cực (điểm Negative trên 0.9) để chủ shop phản hồi sớm.

**🆕 Bổ sung:**

- Alarm, dashboard, SNS topic và log retention cũng khai báo trong `template.yaml` (IaC), không tạo tay.

---

### Bước 7: CI/CD (đóng góp cá nhân)

- GitHub Actions chạy `sam validate`, unit test, `sam build`, `sam deploy`.
- Xác thực bằng OIDC với IAM role, không lưu access key trong GitHub.

**🆕 Bổ sung:**

- IAM role OIDC giới hạn theo repo và branch cụ thể (điều kiện `sub` trong trust policy), quyền deploy theo least privilege.
- Ghi vào bảng "Lab cơ bản → Tôi mở rộng": IaC toàn bộ + CI/CD + OIDC + quét secret.

---

### Bước 8: Kiểm thử và đo lường

- Chức năng: các câu Positive, Negative, Neutral, Mixed rõ ràng.
- Kịch bản lỗi: JSON sai, text rỗng, quá 5.000 byte, không có token, gọi dồn dập để kích hoạt throttling, CSV sai định dạng (vào DLQ).
- Load test nhẹ bằng k6 hoặc Artillery, ghi nhận latency và lỗi.
- Độ chính xác sơ bộ: dùng file CSV mẫu có cột nhãn do bạn tự gán, so sánh với kết quả Comprehend và ghi rõ đây chỉ là đánh giá sơ bộ.
- Kích hoạt alarm thật bằng cách upload một đợt review tiêu cực dồn dập, chụp ảnh alarm chuyển sang ALARM và email nhận được.

**🆕 Bổ sung:**

- Mỗi lỗi gặp khi test ghi ngay vào troubleshooting log (triệu chứng, nguyên nhân gốc, cách xử lý, bài học).
- Nếu dùng review tiếng Việt qua Translate, so sánh độ chính xác trước/sau dịch như một phần của đánh giá sơ bộ.

---

### Bước 9: Dự toán chi phí

- Đặt kịch bản tải, ví dụ 10.000 review/tháng, mỗi review trung bình 300 ký tự.
- Nhập vào AWS Pricing Calculator: Comprehend, Lambda, API Gateway, DynamoDB, S3, CloudFront, Cognito, CloudWatch, SNS, SQS. Xuất link hoặc PDF.
- Viết phần tối ưu: dùng batch API, ARM cho Lambda, DynamoDB on-demand và TTL, S3 lifecycle, log retention, tận dụng Free Tier, Budgets.

> Lưu ý: thiếu phần COST sẽ bị 0 điểm mục Trình bày.

**🆕 Bổ sung:** nếu dùng Translate, thêm vào bảng dự toán.

---

### Bước 10: Demo và báo cáo

- Quay video 3-5 phút: đăng nhập, nhập review, upload CSV, dashboard, CloudWatch, alarm và email, kiểm thử lỗi.
- Giữ link CloudFront hoạt động đến khi chấm xong.
- Hoàn thiện sơ đồ draw.io (tự vẽ), mục Troubleshooting & Reflection từ nhật ký lỗi, rồi dịch báo cáo sang song ngữ.

**🆕 Bổ sung các mục bắt buộc trong báo cáo:**

1. **Lựa chọn dịch vụ và vì sao không dùng VPC.** Kiến trúc serverless thuần không cần Private Subnet/VPC Endpoint. Giải thích rõ, và nêu các biện pháp bảo mật thay thế: S3 Block Public Access + SSE, CloudFront OAC, Cognito + Authorizer, throttling, IAM least privilege, OIDC (không lưu access key), gitleaks.
2. **Bảng "Lab cơ bản → Tôi mở rộng"** (Phụ lục B).
3. **Troubleshooting & Reflection** lấy từ log có cấu trúc (Phụ lục A).
4. **Hạn chế** (ngôn ngữ, độ chính xác sơ bộ, thống kê bằng query GSI, quy mô lab).
5. **Định hướng phát triển** (Phụ lục C).

---

### Bước 11: Clean-up

- Làm trống các S3 bucket (web, upload, export, log) rồi `sam delete`.
- Kiểm tra thủ công: CloudFront, Cognito, DynamoDB, log groups, SNS subscription, alarms, KMS key (nếu có), IAM role OIDC, Budget.
- Xem Cost Explorer sau 24-48 giờ để chắc chắn không còn phát sinh.

---

## Phụ lục A: Mẫu `docs/troubleshooting-log.md` 🆕

Mỗi lỗi một mục. Cập nhật ngay khi gặp, không để đến cuối.

```markdown
## [Bước X] Tên lỗi ngắn gọn - YYYY-MM-DD

- **Triệu chứng:** (thông báo lỗi, hành vi quan sát được, kèm ảnh/log nếu có)
- **Nguyên nhân gốc:** (điều thực sự gây ra lỗi)
- **Cách tìm ra:** (đã tra log nào, đọc tài liệu nào, thử gì)
- **Cách xử lý:** (thay đổi cụ thể, kèm commit nếu có)
- **Bài học:** (lần sau tránh/phát hiện sớm bằng cách nào)
```

Gợi ý các lỗi thường gặp để chú ý ghi lại: IAM thiếu quyền, CORS, Authorizer trả 401/403, presigned URL hết hạn hoặc sai content-type, text vượt 5.000 byte, `BatchDetectSentiment` trả lỗi từng phần, message lặp do SQS gửi lại, trust policy OIDC sai, alarm ở trạng thái `INSUFFICIENT_DATA`.

## Phụ lục B: Bảng "Lab cơ bản → Tôi mở rộng" 🆕

| Hạng mục | Lab cơ bản | Phần tôi mở rộng |
|---|---|---|
| Hạ tầng | Tạo tay trên Console | Toàn bộ khai báo bằng SAM (IaC) |
| Xử lý dữ liệu | Gọi API đồng bộ | Batch pipeline S3 → SQS → DLQ, idempotent |
| Bảo mật | Public API | Cognito, throttling, OAC, least privilege, gitleaks |
| Giám sát | Log mặc định | EMF metric tùy chỉnh, metric math, alarm, dashboard, cảnh báo review rất tiêu cực |
| Triển khai | Deploy tay | CI/CD GitHub Actions + OIDC |
| Đánh giá | Không có | Load test, đo độ chính xác sơ bộ, kích hoạt alarm thật |
| Chi phí | Không có | Pricing Calculator + chiến lược tối ưu |

## Phụ lục C: Định hướng phát triển 🆕

- Dùng Amazon Bedrock để tóm tắt chủ đề phàn nàn (giao hàng chậm, lỗi sản phẩm, đóng gói...).
- Xử lý tiếng Việt tốt hơn: Translate + Comprehend, hoặc dùng mô hình ngôn ngữ trên Bedrock; Comprehend custom classification cho nhãn riêng của shop.
- Tích hợp nguồn review thực tế (Shopee, Lazada, Shopify) qua API/webhook.
- Kênh cảnh báo Slack/Zalo thay cho email.
- Lưu thống kê tổng hợp sẵn bằng DynamoDB Streams; dùng Athena/QuickSight khi dữ liệu lớn.
- Multi-region hoặc backup để tăng độ sẵn sàng.

## Phụ lục D: Checklist đối chiếu tiêu chí 🆕

- [ ] Làm độc lập, có tùy biến so với lab cơ bản (bảng ở Phụ lục B).
- [ ] IaC (SAM) + CI/CD (GitHub Actions + OIDC).
- [ ] Sơ đồ kiến trúc tự vẽ, dùng AWS Architecture Icons.
- [ ] Giải thích lựa chọn dịch vụ và lý do không dùng VPC.
- [ ] Bảo mật: least privilege, không hard-code credentials.
- [ ] Giám sát: log, metric, alarm, dashboard.
- [ ] Dự toán chi phí (Pricing Calculator) + tối ưu + clean-up.
- [ ] Hướng dẫn step-by-step, tái lập được.
- [ ] Kiểm thử chức năng và kịch bản lỗi.
- [ ] Demo trực tiếp hoặc video.
- [ ] Troubleshooting & Reflection (log có cấu trúc).
- [ ] Hạn chế và định hướng phát triển.