---
title: "Dự toán chi phí"
date: 2026-12-12
weight: 10
chapter: false
pre: " <b> 5.9. </b> "
---


#### 9.1 Kịch bản tải

- **10.000 review/tháng**, mỗi review trung bình **300 ký tự**, tiếng Anh, phân tích bằng Comprehend Sentiment.
- ~70% qua API `/analyze`, ~30% qua upload CSV (tổng vẫn 10.000); ~500 request `/upload-url`/tháng; dưới 100 MAU.
- Mỗi lần gọi Lambda ~100 ms, 512 MB (k6 đo trung bình 64 ms ở tải thường). Region Singapore.

Các đại lượng suy ra:

| Dịch vụ | Đại lượng |
|---------|-----------|
| Comprehend | 1 đơn vị = 100 ký tự, tối thiểu 3 đơn vị/request → 10.000 × 3 = **30.000 đơn vị/tháng** |
| Lambda | ~11.000 lần gọi, ~550 GB-giây |
| API Gateway | ~10.500 request |
| DynamoDB | 10.000 lần ghi (item < 1 KB), ~20.000 lần đọc |
| CloudWatch Logs | ~20 MB/tháng |

Kịch bản mở rộng để so sánh: 100.000 và 1.000.000 review/tháng.

#### 9.2 Nhập vào AWS Pricing Calculator

Vào [calculator.aws](https://calculator.aws) → **Create estimate**, thêm từng dịch vụ với region **Asia Pacific (Singapore)**:

| Dịch vụ | Cách nhập |
|---------|-----------|
| Amazon Comprehend | Sentiment analysis (NLP), 30.000 đơn vị/tháng |
| AWS Lambda | x86 (sau đó so với ARM), 11.000 request, 100 ms, 512 MB |
| Amazon API Gateway | REST API, 10.500 request, không cache |
| Amazon DynamoDB | On-demand, Standard, 1 GB, 10.000 ghi + 20.000 đọc (eventually consistent) |
| Amazon S3 | Standard, 1 GB, 500 PUT, 2.000 GET |
| Amazon CloudFront | 1 GB ra internet, 10.000 request HTTPS |
| Amazon Cognito | User pool, 100 MAU, gói Essentials (hoặc Lite) |
| Amazon CloudWatch | 3 custom metric, số alarm thực tế, 1 dashboard, 0,02 GB log |
| Amazon SNS | Email, ~500 thông báo |
| Amazon SQS | Standard, ~1.000 request (tính cả DLQ) |

**Kết quả dự kiến để đối chiếu** (số trong Calculator mới là số chính thức; giá Singapore của DynamoDB, S3, CloudFront, SNS, SQS cần đối chiếu lại):

| Dịch vụ | Giá đầy đủ/tháng |
|---------|------------------|
| Comprehend | ≈ 3,00 USD |
| Lambda | ≈ 0,01 USD |
| API Gateway | ≈ 0,04 USD |
| DynamoDB | ≈ 0,03 USD |
| S3 | ≈ 0,05 USD |
| CloudFront, Cognito, SNS, SQS | ≈ 0 |
| CloudWatch | ≈ 0–1,3 USD |
| **Tổng** | **≈ 4–5 USD** (gần 0 trong 12 tháng đầu nhờ Free Tier) |

**Độ nhạy theo quy mô** (ước tính thô):

| Review/tháng | Comprehend | Tổng ước tính |
|--------------|-----------|---------------|
| 10.000 | 3 USD | ≈ 4–5 USD |
| 100.000 | 30 USD | ≈ 35–40 USD |
| 1.000.000 | 300 USD | ≈ 310–330 USD |

Comprehend chiếm gần như toàn bộ chi phí ở mọi quy mô, các dịch vụ còn lại gần như không đáng kể.

**Xuất link/PDF:** My Estimate → **Share** → Agree and continue → copy public link; **Export** → PDF (hoặc CSV). Trong báo cáo dán link, đính kèm PDF và chụp bảng tổng. Link Calculator công khai với ai có link nên không nhập thông tin nhạy cảm vào phần mô tả.

![Thêm dịch vụ vào estimate](/images/5-Workshop/step9/s9-01.png)
![Cấu hình Comprehend](/images/5-Workshop/step9/s9-02.png)
![Cấu hình các dịch vụ khác](/images/5-Workshop/step9/s9-03.png)
![Cấu hình CloudWatch, SNS, SQS](/images/5-Workshop/step9/s9-04.png)
![Bảng tổng My Estimate](/images/5-Workshop/step9/s9-05.png)
![Export PDF / link chia sẻ](/images/5-Workshop/step9/s9-06.png)

#### 9.3 Tối ưu chi phí

| # | Biện pháp | Cách làm | Hiệu quả |
|---|-----------|----------|----------|
| 1 | **Batch API** | `BatchDetectSentiment` (tối đa 25 văn bản/lần) cho luồng CSV | Giảm số lần gọi và thời gian Lambda, tránh throttling. Không giảm giá Comprehend (mỗi văn bản vẫn tối thiểu 3 đơn vị) |
| 2 | **Lambda ARM (Graviton2)** | Dùng `arm64`, kiểm tra thư viện tương thích | Giá GB-giây thấp hơn x86 ~20%; ở quy mô này chỉ tiết kiệm vài cent |
| 3 | **DynamoDB on-demand + TTL** | Giữ on-demand (tải nhỏ, không đều), bật TTL `expires_at` | Không trả tiền năng lực thừa; xóa bằng TTL miễn phí |
| 4 | **S3 lifecycle** | Xóa object `uploads/` sau 7–30 ngày, dọn multipart dở sau 7 ngày | Dung lượng không tăng mãi |
| 5 | **Log retention** | Retention 7–14 ngày cho mọi log group; hạn chế log DEBUG | Ingestion là phần đắt của CloudWatch Logs (0,50 USD/GB) |
| 6 | **Tận dụng Free Tier** | Comprehend 50.000 đơn vị/tháng (12 tháng), Lambda 1 triệu request, API Gateway 1 triệu request (12 tháng), Cognito 10.000 MAU, CloudWatch 10 metric/10 alarm/5 GB log | Kịch bản 10.000 review nằm gọn trong Free Tier. Comprehend và API Gateway hết ưu đãi sau 12 tháng |
| 7 | **AWS Budgets** | Cost budget 10 USD/tháng, cảnh báo 50%, 80% (thực tế), 100% (dự báo) | Phát hiện sớm chi phí vượt dự kiến |
| 8 | **Giảm lời gọi dư** | Loại review trùng trước khi gọi Comprehend; giữ giới hạn 5.000 byte | Giảm số đơn vị Comprehend bị tính |
| 9 | **Hướng mở rộng: HTTP API** | Đổi REST API sang HTTP API (~1 USD so với 3,50 USD/triệu request) | Chỉ đáng khi lưu lượng lớn; cần kiểm tra lại throttling và authorizer |

**Kết luận gợi ý:** chi phí vận hành ước tính khoảng **4–5 USD/tháng** ở 10.000 review (dưới ngưỡng 10 USD), chủ yếu là Comprehend. Các biện pháp có tác dụng rõ nhất là kiểm soát lượng văn bản gửi Comprehend, đặt retention cho log và thiết lập Budgets; ARM, batch và TTL là cải tiến nhỏ có lợi khi hệ thống lớn hơn.

#### Dọn dẹp tài nguyên (khi kết thúc lab)

Để tránh phát sinh chi phí: xóa CloudFront distribution (disable trước), S3 bucket (`sentiment-uploads-*`, `sentiment-frontend-*`, `sentiment-cloudtrail-*`), API Gateway `sentiment-api`, các Lambda `sentiment-*`, SQS (`sentiment-batch-queue`, `sentiment-batch-dlq`), bảng DynamoDB `sentiment-results`, Cognito User Pool, SNS topic, CloudWatch alarms/dashboard (`sentiment-*`), CloudTrail `sentiment-trail`, IAM role `sentiment-*` và `github-actions-lambda-deploy`. Giữ lại Budget.

#### Kết quả cần có

- [x] Link/PDF Pricing Calculator với đủ 10 dịch vụ.
- [x] Bảng tối ưu chi phí và kết luận so với mục tiêu < 10 USD/tháng.
