---
title: "Bản đề xuất"
date: 2026-12-12
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Hệ thống phân tích review khách hàng cho shop thương mại điện tử nhỏ
## Giải pháp AWS Serverless phát hiện sớm review tiêu cực và theo dõi xu hướng cảm xúc

### 1. Tóm tắt điều hành
Hệ thống phân tích review khách hàng (*Review Insight Platform*) được thiết kế dành cho các chủ shop thương mại điện tử quy mô nhỏ (1–3 người vận hành, vài chục đến vài trăm đơn mỗi ngày) bán hàng trên các sàn như Shopee, TikTok Shop, Lazada hoặc website riêng. Hệ thống tự động thu thập review, phân loại cảm xúc (tích cực / trung tính / tiêu cực), trích xuất chủ đề khách hàng phàn nàn (chất lượng sản phẩm, giao hàng, đóng gói, thái độ phục vụ…), gửi **cảnh báo gần thời gian thực** khi có review tiêu cực và hiển thị **xu hướng cảm xúc theo thời gian** trên bảng điều khiển web.

Nền tảng được xây dựng hoàn toàn trên các dịch vụ AWS Serverless (API Gateway, Lambda, SQS, DynamoDB, Amazon Bedrock, SNS/SES, Cognito, Amplify) theo mô hình trả tiền theo mức sử dụng, nên chi phí vận hành chỉ ở mức vài USD mỗi tháng — phù hợp với ngân sách của shop nhỏ.

### 2. Tuyên bố vấn đề
*Vấn đề hiện tại*
- Chủ shop nhỏ thường tự đọc review thủ công trên từng sàn. Khi lượng đơn tăng, review tiêu cực dễ bị bỏ sót hoặc phát hiện quá muộn, gây ảnh hưởng đến điểm đánh giá gian hàng, tỷ lệ chuyển đổi và uy tín thương hiệu.
- Review phân tán trên nhiều kênh bán hàng, không có nơi tập trung để xem tổng quan và so sánh.
- Rất khó nhận ra xu hướng (ví dụ: tuần này khách phàn nàn về giao hàng tăng đột biến) nếu chỉ đọc từng review rời rạc.
- Các công cụ social listening / quản lý trải nghiệm khách hàng thương mại có chi phí cao, nhiều tính năng không cần thiết và phần lớn không xử lý tốt tiếng Việt (tiếng lóng, viết tắt, không dấu, emoji).

*Giải pháp*
Hệ thống thực hiện luồng xử lý sau:
1. **Thu thập review**: chủ shop tải lên tệp CSV/Excel xuất từ sàn, nhập review thủ công, hoặc gửi review qua API/webhook (API Gateway + Lambda). Review được đưa vào hàng đợi Amazon SQS để xử lý bất đồng bộ, chống mất dữ liệu khi lượng review tăng đột biến.
2. **Phân tích bằng AI**: AWS Lambda gọi Amazon Bedrock (mô hình ngôn ngữ nhỏ, chi phí thấp như Amazon Nova Lite) để phân loại cảm xúc, chấm điểm mức độ tiêu cực, gán nhãn chủ đề và tóm tắt lý do phàn nàn bằng tiếng Việt. Phương án này được chọn vì Amazon Comprehend hiện chưa hỗ trợ phân tích cảm xúc cho tiếng Việt.
3. **Lưu trữ**: kết quả lưu vào Amazon DynamoDB (truy vấn nhanh cho dashboard); dữ liệu gốc lưu trong Amazon S3 để lưu trữ và phân tích lại về sau.
4. **Cảnh báo sớm**: khi review có điểm tiêu cực vượt ngưỡng (hoặc số review tiêu cực tăng bất thường trong khung thời gian ngắn), Lambda gửi thông báo qua Amazon SNS/SES (email, có thể mở rộng sang Telegram/Zalo qua webhook).
5. **Theo dõi xu hướng**: EventBridge Scheduler chạy tác vụ tổng hợp theo ngày/tuần để tính tỷ lệ cảm xúc, các chủ đề nổi bật và so sánh với kỳ trước.
6. **Bảng điều khiển**: ứng dụng web Next.js lưu trữ trên AWS Amplify, đăng nhập bằng Amazon Cognito, hiển thị biểu đồ xu hướng, danh sách review tiêu cực cần xử lý và cho phép đánh dấu trạng thái đã phản hồi.

*Lợi ích và hoàn vốn đầu tư (ROI)*
- Rút ngắn thời gian phát hiện review tiêu cực từ hàng ngày xuống vài phút, giúp chủ shop kịp thời liên hệ, hoàn tiền/đổi hàng và hạn chế ảnh hưởng đến uy tín gian hàng.
- Tiết kiệm thời gian đọc và tổng hợp review thủ công (ước tính 3–5 giờ/tuần), đồng thời đưa ra dữ liệu cụ thể để cải thiện sản phẩm và quy trình giao hàng.
- Chi phí vận hành ước tính khoảng 1 USD/tháng (khoảng 12 USD/năm), không có chi phí phần cứng; chỉ cần giữ lại được một vài khách hàng nhờ xử lý kịp thời một review tiêu cực là đã bù đắp chi phí. Thời gian hoàn vốn dự kiến dưới 3 tháng.
- Nền tảng có thể mở rộng thành công cụ phân tích review đa shop, hoặc tích hợp thêm chatbot/gợi ý phản hồi tự động trong tương lai.

### 3. Kiến trúc giải pháp
Hệ thống áp dụng kiến trúc hướng sự kiện (event-driven) trên AWS Serverless. Review đi vào qua API Gateway hoặc S3, được đệm bằng SQS, xử lý bởi Lambda với Amazon Bedrock, lưu vào DynamoDB và hiển thị trên ứng dụng web được bảo mật bởi Cognito.

<!-- Thay bằng sơ đồ kiến trúc của bạn (vẽ bằng draw.io hoặc AWS Architecture Icons) -->
![Review Insight Platform Architecture](/images/2-Proposal/platform_architecture.jpeg)



*Dịch vụ AWS sử dụng*
- *Amazon API Gateway*: Cổng API cho ứng dụng web và webhook nhận review.
- *AWS Lambda*: Xử lý nhập liệu, phân tích review, tổng hợp xu hướng và gửi cảnh báo (khoảng 4 hàm).
- *Amazon SQS*: Hàng đợi đệm review, kèm Dead-Letter Queue cho các review xử lý lỗi.
- *Amazon Bedrock*: Phân loại cảm xúc, gán chủ đề và tóm tắt lý do phàn nàn bằng tiếng Việt.
- *Amazon DynamoDB*: Lưu review đã phân tích và số liệu tổng hợp theo ngày/tuần.
- *Amazon S3*: Lưu tệp review gốc tải lên và bản sao dữ liệu phục vụ phân tích lại.
- *Amazon SNS / SES*: Gửi cảnh báo review tiêu cực qua email.
- *Amazon EventBridge Scheduler*: Kích hoạt tác vụ tổng hợp định kỳ.
- *AWS Amplify*: Lưu trữ giao diện web Next.js.
- *Amazon Cognito*: Quản lý đăng nhập và phân quyền cho chủ shop/nhân viên.
- *Amazon CloudWatch*: Giám sát log, metric và cảnh báo ngân sách/lỗi.

*Thiết kế thành phần*
- *Thu thập dữ liệu*: Tải lên CSV/Excel, nhập tay hoặc gọi API; chuẩn hóa về một định dạng chung (mã đơn, sản phẩm, số sao, nội dung, thời gian, kênh bán).
- *Tiền xử lý*: Làm sạch văn bản, loại bỏ review trùng lặp, kết hợp số sao đánh giá làm tín hiệu bổ sung cho mô hình.
- *Phân tích AI*: Prompt có cấu trúc yêu cầu mô hình trả về JSON (cảm xúc, điểm tiêu cực, chủ đề, tóm tắt); gom nhiều review trong một lần gọi để giảm chi phí.
- *Cảnh báo*: Quy tắc ngưỡng (ví dụ review 1–2 sao hoặc điểm tiêu cực ≥ 0,8) và phát hiện tăng đột biến (ví dụ ≥ 3 review tiêu cực cùng sản phẩm trong 24 giờ).
- *Lưu trữ & truy vấn*: DynamoDB với khóa theo shop/sản phẩm/thời gian, chỉ mục phụ theo cảm xúc để truy vấn nhanh danh sách review tiêu cực.
- *Giao diện web*: Dashboard (tỷ lệ cảm xúc theo ngày/tuần, top chủ đề phàn nàn, review cần xử lý) và trang cấu hình ngưỡng cảnh báo.
- *Quản lý người dùng*: Cognito với nhóm người dùng *chủ shop* và *nhân viên*.

### 4. Triển khai kỹ thuật
*Các giai đoạn triển khai*
Dự án được chia thành 4 giai đoạn, gồm 12 bước (Bước 0–11):

**Giai đoạn 1 – Chuẩn bị và nền tảng (Bước 0)**
- Cài đặt công cụ: Python 3.12, Git, AWS CLI v2, SAM CLI.
- Bảo mật tài khoản: bật MFA cho root, làm việc bằng IAM user hoặc IAM Identity Center. Chọn Region `ap-southeast-1` và kiểm tra Amazon Comprehend khả dụng.
- Kiểm soát chi phí: tạo AWS Budget 10 USD/tháng, cảnh báo ở 50% và 80%.
- Viết problem statement ngắn và **tiêu chí thành công đo được**:
    - `/analyze` phản hồi dưới 2 giây.
    - Xử lý tệp CSV 1.000 review dưới 1 phút.
    - Gửi email cảnh báo khi tỉ lệ review tiêu cực vượt ngưỡng.
    - Chi phí vận hành dưới X USD/tháng (X chốt sau khi dự toán ở Bước 9).
- Tạo repository, `.gitignore`, `docs/troubleshooting-log.md` (nhật ký lỗi dùng cho phần Troubleshooting & Reflection) và bật quét secret bằng gitleaks.

**Giai đoạn 2 – Xây dựng backend và API (Bước 1–4)**
- *Bước 1 – Backend lõi*:
    - DynamoDB với khóa chính `id` và các trường `product_id`, `sentiment`, `scores`, `created_at`, `expires_at` (bật TTL).
    - Hai GSI: `product_id` + `created_at` (xem theo sản phẩm) và `sentiment` + `created_at` (lấy nhanh review tiêu cực).
    - Lambda `analyze` gọi `DetectSentiment`, ghi vào DynamoDB và ghi log JSON có cấu trúc.
    - Kiểm tra bằng `curl`, xem dữ liệu trong DynamoDB và log trong CloudWatch.
- *Bước 2 – Xác thực và chống lạm dụng*:
    - Cognito User Pool, App Client và Cognito Authorizer cho API Gateway.
    - Usage plan/throttling ở stage để chống lạm dụng và tránh tốn chi phí Comprehend.
    - Kiểm thử: gọi không token trả về 401, có token trả về 200.
- *Bước 3 – Batch pipeline xử lý CSV*:
    - API `/upload-url` trả về presigned URL để tải CSV lên S3 (bật Block Public Access và mã hóa SSE).
    - S3 Event gửi vào SQS, kèm Dead-Letter Queue (`maxReceiveCount` = 3).
    - Lambda `batch` đọc CSV, kiểm tra từng dòng, gọi `BatchDetectSentiment` (tối đa 25 văn bản/lần) và ghi DynamoDB bằng batch write.
    - Xử lý **idempotent** (chạy lại không tạo bản ghi trùng), bỏ qua dòng lỗi và ghi log dòng lỗi.
    - Kiểm thử: CSV hợp lệ, CSV thiếu cột, text rỗng, text vượt 5.000 byte.
- *Bước 4 – API đọc dữ liệu*:
    - `GET /reviews?sentiment=NEGATIVE&product_id=...`
    - `GET /stats/products`: số review và tỉ lệ cảm xúc theo sản phẩm.
    - `GET /stats/trend?days=30`: xu hướng cảm xúc theo ngày.
    - Thống kê được gom bằng truy vấn GSI; với quy mô này không cần Athena hay QuickSight.

**Giai đoạn 3 – Frontend, giám sát và CI/CD (Bước 5–7)**
- *Bước 5 – Frontend*:
    - Web tĩnh (HTML/JS thuần hoặc React) gồm: đăng nhập, form nhập review, upload CSV, bảng review tiêu cực, biểu đồ theo sản phẩm và xu hướng (Chart.js).
    - Lưu trên S3 (private), phân phối qua CloudFront với Origin Access Control (OAC).
    - Đổi CORS của API từ `*` sang domain CloudFront.
- *Bước 6 – Giám sát và cảnh báo (điểm nhấn của đề tài)*:
    - Metric tùy chỉnh bằng CloudWatch EMF: `ReviewsAnalyzed`, `NegativeReviews`, `AnalyzeLatency`.
    - Alarm: Lambda errors/throttles; API Gateway 5xx và latency; DLQ có message (`ApproximateNumberOfMessagesVisible` > 0); tỉ lệ review tiêu cực vượt ngưỡng (metric math = `NegativeReviews` / `ReviewsAnalyzed`); chi phí vượt ngưỡng (AWS Budget).
    - Tất cả cảnh báo gửi về SNS email; thêm một CloudWatch Dashboard tổng hợp.
    - Đặt log retention 7–14 ngày và bật CloudTrail.
    - Mở rộng: cảnh báo tức thời cho từng review rất tiêu cực (điểm Negative > 0,9) để chủ shop phản hồi sớm.
- *Bước 7 – CI/CD (đóng góp cá nhân)*:
    - GitHub Actions chạy `sam validate`, unit test, `sam build`, `sam deploy`.
    - Xác thực bằng OIDC với IAM role, không lưu access key trong GitHub.

**Giai đoạn 4 – Kiểm thử, dự toán, demo và dọn dẹp (Bước 8–11)**
- *Bước 8 – Kiểm thử và đo lường*:
    - Chức năng: các câu Positive, Negative, Neutral, Mixed rõ ràng.
    - Kịch bản lỗi: JSON sai, text rỗng, text quá 5.000 byte, không có token, gọi dồn dập để kích hoạt throttling, CSV sai định dạng (vào DLQ).
    - Load test nhẹ bằng k6 hoặc Artillery, ghi nhận latency và tỉ lệ lỗi.
    - Độ chính xác sơ bộ: dùng CSV mẫu có cột nhãn do nhóm tự gán, so sánh với kết quả Comprehend và ghi rõ đây chỉ là đánh giá sơ bộ.
    - Kích hoạt alarm thật bằng cách upload một đợt review tiêu cực dồn dập; chụp ảnh alarm chuyển sang `ALARM` và email nhận được.
- *Bước 9 – Dự toán chi phí*:
    - Kịch bản tải: 10.000 review/tháng, trung bình 300 ký tự/review.
    - Nhập vào AWS Pricing Calculator: Comprehend, Lambda, API Gateway, DynamoDB, S3, CloudFront, Cognito, CloudWatch, SNS, SQS; xuất link hoặc PDF.
    - Phần tối ưu chi phí: dùng batch API, Lambda ARM (Graviton), DynamoDB on-demand + TTL, S3 lifecycle, log retention, tận dụng Free Tier và Budgets.
- *Bước 10 – Demo và báo cáo*:
    - Quay video 3–5 phút: đăng nhập, nhập review, upload CSV, dashboard, CloudWatch, alarm và email, kiểm thử lỗi.
    - Giữ link CloudFront hoạt động đến khi chấm xong.
    - Hoàn thiện sơ đồ kiến trúc (draw.io), mục Troubleshooting & Reflection từ nhật ký lỗi và dịch báo cáo sang song ngữ.
- *Bước 11 – Clean-up*:
    - Làm trống các S3 bucket (web, upload, export, log) rồi chạy `sam delete`.
    - Kiểm tra thủ công các tài nguyên còn sót: CloudFront, Cognito, DynamoDB, log groups, SNS subscription, alarms, KMS key (nếu có), IAM role OIDC, Budget.
    - Xem Cost Explorer sau 24–48 giờ để chắc chắn không còn phát sinh chi phí.

*Yêu cầu kỹ thuật*
- *Ngôn ngữ và công cụ*: Python 3.12 cho Lambda (kiến trúc ARM), AWS SAM làm công cụ hạ tầng dưới dạng mã, Git/GitHub, GitHub Actions, gitleaks, AWS CLI v2.
- *Dịch vụ AWS*: Amazon Comprehend (`DetectSentiment`, `BatchDetectSentiment`), API Gateway, Lambda, DynamoDB (on-demand, TTL, 2 GSI), S3, SQS + DLQ, Cognito, CloudFront (OAC), CloudWatch (EMF, Alarms, Dashboard, Logs), SNS, CloudTrail, AWS Budgets.
- *Giới hạn của Comprehend cần tuân thủ*: mỗi văn bản tối đa 5.000 byte; `BatchDetectSentiment` tối đa 25 văn bản mỗi lần gọi; cần xác định ngôn ngữ đầu vào được hỗ trợ (xem mục Rủi ro).
- *Bảo mật*: đặc quyền tối thiểu cho IAM role, S3 Block Public Access và SSE, HTTPS, không lưu access key trong repo/GitHub (gitleaks + OIDC), CORS giới hạn theo domain CloudFront.
- *Frontend*: HTML/JS thuần hoặc React, Chart.js, đăng nhập qua Cognito.
- *Kiểm thử*: unit test, kiểm thử chức năng và kịch bản lỗi, load test bằng k6/Artillery.

### 5. Lộ trình & Mốc triển khai
- *Trước thực tập (Tháng 0)*: Khảo sát nhu cầu chủ shop nhỏ, thu thập tập review mẫu và xác định các chủ đề phàn nàn phổ biến.
- *Thực tập (Tháng 1–3)*:
    - Tháng 1: Học các dịch vụ AWS cần thiết, thiết kế kiến trúc, thử nghiệm prompt phân tích cảm xúc và ước tính chi phí.
    - Tháng 2: Xây dựng luồng nhập liệu, phân tích, lưu trữ và cảnh báo; điều chỉnh kiến trúc để tối ưu chi phí.
    - Tháng 3: Hoàn thiện dashboard xu hướng, kiểm thử với dữ liệu thực, triển khai và viết tài liệu/workshop.
- *Sau triển khai*: Thu thập phản hồi từ chủ shop, cải thiện độ chính xác mô hình và nghiên cứu tích hợp trực tiếp với API của các sàn thương mại điện tử.

### 6. Ước tính ngân sách
> Các số liệu dưới đây là ước tính ban đầu với giả định khoảng **3.000 review/tháng**, mỗi review khoảng 100 token, chạy tại một Region AWS; sẽ được cập nhật chính xác bằng [AWS Pricing Calculator](https://calculator.aws/) trong giai đoạn 2.

*Chi phí hạ tầng (ước tính mỗi tháng)*
- AWS Lambda: 0,00 USD (trong hạn mức miễn phí, khoảng 20.000 lượt gọi).
- Amazon API Gateway: 0,01 USD (khoảng 5.000 request).
- Amazon SQS: 0,00 USD (dưới 1 triệu request).
- Amazon Bedrock (Amazon Nova Lite, gom review): 0,15 USD (khoảng 1,2 triệu token đầu vào, 0,2 triệu token đầu ra).
- Amazon DynamoDB (on-demand): 0,10 USD.
- Amazon S3: 0,05 USD (dưới 2 GB).
- Amazon SNS / SES: 0,01 USD (email cảnh báo).
- Amazon EventBridge Scheduler: 0,00 USD.
- AWS Amplify (lưu trữ & build): 0,35 USD.
- Amazon Cognito: 0,00 USD (dưới 10.000 MAU).
- Amazon CloudWatch (log & cảnh báo ngân sách): 0,30 USD.

*Tổng*: khoảng 1,0 USD/tháng, khoảng 12 USD/12 tháng.
- *Phần cứng*: 0 USD (không cần thiết bị chuyên dụng).

### 7. Đánh giá rủi ro
*Ma trận rủi ro*
- Mô hình phân loại sai cảm xúc (tiếng lóng, mỉa mai, viết không dấu): Ảnh hưởng cao, xác suất trung bình.
- Khó lấy dữ liệu review tự động từ các sàn (API hạn chế): Ảnh hưởng trung bình, xác suất cao.
- Vượt ngân sách do lượng review hoặc số lần gọi mô hình tăng: Ảnh hưởng trung bình, xác suất thấp.
- Lộ thông tin cá nhân của khách hàng trong nội dung review: Ảnh hưởng cao, xác suất thấp.
- Cảnh báo quá nhiều (false positive) gây mệt mỏi cho chủ shop: Ảnh hưởng trung bình, xác suất trung bình.

*Chiến lược giảm thiểu*
- Chất lượng mô hình: Kết hợp số sao đánh giá với kết quả mô hình, đánh giá trên tập dữ liệu gán nhãn thủ công, cho phép chủ shop sửa nhãn và dùng phản hồi này để cải thiện prompt.
- Nguồn dữ liệu: Hỗ trợ tải lên CSV/Excel và API chung làm phương án chính; tích hợp API sàn là hướng mở rộng.
- Chi phí: Đặt AWS Budgets và cảnh báo, giới hạn số lần gọi Bedrock mỗi ngày, gom review khi gọi mô hình.
- Quyền riêng tư: Ẩn thông tin cá nhân trước khi gửi đến mô hình, mã hóa dữ liệu, phân quyền IAM tối thiểu.
- Cảnh báo: Cho phép tùy chỉnh ngưỡng và gộp các cảnh báo thành bản tóm tắt theo khung giờ.

*Kế hoạch dự phòng*
- Nếu Bedrock không khả dụng hoặc vượt hạn mức: review được giữ trong SQS/DLQ và xử lý lại sau; có thể tạm thời phân loại theo số sao.
- Dùng AWS CDK/CloudFormation để dựng lại toàn bộ hạ tầng nhanh chóng khi cần.
- Nếu chi phí vượt kiểm soát: tạm dừng phân tích tự động và chuyển sang phân tích theo lô theo lịch.

### 8. Kết quả kỳ vọng
*Cải tiến kỹ thuật*: Chủ shop nhận được cảnh báo review tiêu cực trong vòng vài phút thay vì phát hiện thủ công sau nhiều giờ hoặc nhiều ngày; có bảng điều khiển tập trung theo dõi xu hướng cảm xúc và các chủ đề phàn nàn nổi bật. Mục tiêu độ chính xác phân loại cảm xúc từ 85% trở lên trên tập kiểm thử tiếng Việt.
*Giá trị dài hạn*: Kho dữ liệu review đã được gán nhãn làm nền tảng cải thiện sản phẩm, chăm sóc khách hàng và có thể tái sử dụng cho các nghiên cứu AI sau này; kiến trúc serverless dễ mở rộng sang nhiều shop và nhiều kênh bán hàng với chi phí thấp.
