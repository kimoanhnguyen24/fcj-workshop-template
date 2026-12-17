---
title: "Workshop"
date: 2026-12-12
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Workshop: Hệ thống phân tích review khách hàng (AWS Serverless)

#### Tổng quan

Workshop hướng dẫn xây dựng từng bước **hệ thống phân tích review khách hàng cho shop thương mại điện tử nhỏ**: tiếp nhận review (từng review hoặc file CSV), phân tích cảm xúc bằng **Amazon Comprehend**, lưu vào **DynamoDB**, hiển thị trên web và **cảnh báo qua email** khi review tiêu cực tăng cao. Toàn bộ chạy serverless, chi phí ước tính khoảng 4–5 USD/tháng ở 10.000 review.

> [!NOTE]
> Workshop dùng Comprehend với **tiếng Anh** (`LanguageCode="en"`) vì Comprehend chưa hỗ trợ phân tích cảm xúc tiếng Việt. Phương án Bedrock cho tiếng Việt được nêu ở mục [Bản đề xuất](../2-proposal/) như hướng mở rộng.

#### Kiến trúc tổng thể

![Kiến trúc tổng thể](/images/5-Workshop/Architecture.png)

#### Tiêu chí thành công (đo được)

| # | Tiêu chí | Kết quả đo ở |
|---|----------|--------------|
| 1 | `/analyze` phản hồi dưới 2 giây (p95) | [Bước 8](5.8-testing/) (k6) |
| 2 | Xử lý CSV 1.000 review dưới 1 phút | [Bước 3](5.3-batch-pipeline/), [Bước 8](5.8-testing/) |
| 3 | Có email cảnh báo khi tỉ lệ review tiêu cực vượt ngưỡng | [Bước 6](5.6-monitoring-alerting/), [Bước 8](5.8-testing/) |
| 4 | Chi phí vận hành dưới 10 USD/tháng | [Bước 9](5.9-cost-estimation/) |

#### Các bước thực hiện

| Bước | Nội dung |
|------|----------|
| [Bước 0](5.0-preparation/) | Chuẩn bị: bảo mật tài khoản, region, Budget, repo, gitleaks |
| [Bước 1](5.1-core-backend/) | Backend lõi: DynamoDB + 2 GSI, Lambda `analyze`, API Gateway |
| [Bước 2](5.2-cognito-throttling/) | Cognito, Authorizer, throttling |
| [Bước 3](5.3-batch-pipeline/) | Batch pipeline: presigned URL, S3 → SQS (+DLQ) → Lambda batch |
| [Bước 4](5.4-read-api/) | API đọc dữ liệu: `/reviews`, `/stats/products`, `/stats/trend` |
| [Bước 5](5.5-frontend/) | Frontend: S3 private + CloudFront (OAC), Chart.js, CORS |
| [Bước 6](5.6-monitoring-alerting/) | Giám sát & cảnh báo: EMF, Alarm, Dashboard, CloudTrail, cảnh báo tức thời |
| [Bước 7](5.7-cicd/) | CI/CD: GitHub Actions + OIDC |
| [Bước 8](5.8-testing/) | Kiểm thử & đo lường: chức năng, lỗi, k6, độ chính xác, kích hoạt alarm thật |
| [Bước 9](5.9-cost-estimation/) | Dự toán & tối ưu chi phí |

#### Quy ước

- Region: **ap-southeast-1 (Singapore)**. Tên tài nguyên đều có tiền tố `sentiment-`.
- `<ACCOUNT_ID>` là ID tài khoản AWS 12 chữ số của bạn; `<API_ID>`, `<CLOUDFRONT_DOMAIN>`… là giá trị bạn ghi lại khi tạo tài nguyên.
- Không đưa **mật khẩu, token, access key, Account ID, email thật** vào repo hay ảnh chụp màn hình. Hãy che thông tin trước khi đưa ảnh vào báo cáo.
