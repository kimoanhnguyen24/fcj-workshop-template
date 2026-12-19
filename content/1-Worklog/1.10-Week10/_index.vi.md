---
title: "Worklog Tuần 10"
date: 2026-11-30
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Chuẩn bị môi trường và bảo mật tài khoản cho đề tài **Hệ thống phân tích review khách hàng** (Python 3.12, Git, AWS CLI v2, SAM CLI, MFA, AWS Budgets).
* Xác định problem statement, tiêu chí thành công đo được và kiểm tra khả năng sử dụng Amazon Comprehend (Region, ngôn ngữ được hỗ trợ).
* Xây dựng backend lõi: DynamoDB (2 GSI, TTL) và Lambda `analyze` gọi `DetectSentiment`, ghi log JSON có cấu trúc.
* Thêm xác thực Amazon Cognito cho API Gateway và throttling để chống lạm dụng.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | - **Bước 0: Chuẩn bị** <br>&emsp; + Cài Python 3.12, Git, AWS CLI v2, SAM CLI <br>&emsp; + Bật MFA cho root, dùng IAM user/Identity Center để làm việc <br>&emsp; + Chọn Region `ap-southeast-1`, kiểm tra Amazon Comprehend khả dụng <br>&emsp; + Tạo AWS Budget 10 USD/tháng, cảnh báo ở 50% và 80% <br> - Viết problem statement và tiêu chí thành công đo được <br>&emsp; + `/analyze` phản hồi dưới 2 giây <br>&emsp; + Xử lý CSV 1.000 review dưới 1 phút <br>&emsp; + Có email cảnh báo khi tỉ lệ review tiêu cực vượt ngưỡng <br>&emsp; + Chi phí vận hành dưới X USD/tháng | 30/11/2026 | 30/11/2026 | <https://docs.aws.amazon.com/comprehend/latest/dg/what-is.html> |
| 3 | - Tìm hiểu giới hạn của Amazon Comprehend <br>&emsp; + Ngôn ngữ được hỗ trợ cho phân tích cảm xúc, từ đó chọn hướng xử lý dữ liệu tiếng Việt (dịch trước bằng Amazon Translate hoặc dùng dữ liệu tiếng Anh) <br>&emsp; + Mỗi văn bản tối đa 5.000 byte, `BatchDetectSentiment` tối đa 25 văn bản/lần <br> - **Thực hành:** Tạo repository, `.gitignore`, `docs/troubleshooting-log.md` và bật quét secret bằng gitleaks <br> - Thử gọi `DetectSentiment` bằng AWS CLI với vài câu mẫu | 01/12/2026 | 01/12/2026 | <https://docs.aws.amazon.com/comprehend/latest/dg/supported-languages.html> |
| 4 | - **Bước 1: Backend lõi (1/2)** <br>&emsp; + Tạo template AWS SAM cho bảng DynamoDB: khóa chính `id`, các trường `product_id`, `sentiment`, `scores`, `created_at`, `expires_at` (bật TTL) <br>&emsp; + Thêm hai GSI: `product_id` + `created_at` (xem theo sản phẩm) và `sentiment` + `created_at` (lấy nhanh review tiêu cực) | 02/12/2026 | 02/12/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html> |
| 5 | - **Bước 1: Backend lõi (2/2)** <br>&emsp; + Viết Lambda `analyze` (Python 3.12, ARM): kiểm tra đầu vào, gọi `DetectSentiment`, ghi DynamoDB, ghi log JSON có cấu trúc <br>&emsp; + Tạo endpoint `POST /analyze` trên API Gateway <br>&emsp; + Kiểm tra bằng `curl`, xem dữ liệu trong DynamoDB và log trong CloudWatch <br>&emsp; + Ghi các lỗi gặp phải vào `docs/troubleshooting-log.md` | 03/12/2026 | 03/12/2026 | <https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html> |
| 6 | - **Bước 2: Cognito + throttling** <br>&emsp; + Tạo Cognito User Pool, App Client và Cognito Authorizer cho API Gateway <br>&emsp; + Cấu hình usage plan/throttling ở stage để chống lạm dụng và tránh tốn chi phí Comprehend <br> - **Thực hành:** Kiểm thử gọi không token trả về 401, có token trả về 200 <br> - Tổng kết tuần, cập nhật nhật ký lỗi | 04/12/2026 | 04/12/2026 | <https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html> |


### Kết quả đạt được tuần 10:

* Hoàn thành chuẩn bị môi trường và bảo mật tài khoản (MFA, IAM user/Identity Center, AWS Budgets với cảnh báo 50% và 80%).
* Xác định rõ bài toán, các tiêu chí thành công đo được và các giới hạn của Amazon Comprehend (ngôn ngữ, 5.000 byte, 25 văn bản/lần).
* Xây dựng xong backend lõi bằng AWS SAM:
  * DynamoDB với TTL và 2 GSI (theo sản phẩm, theo cảm xúc)
  * Lambda `analyze` gọi `DetectSentiment`, lưu kết quả và ghi log JSON có cấu trúc
* Bảo vệ API bằng Cognito Authorizer và throttling; kiểm thử được kịch bản 401 (không token) và 200 (có token).
* Thiết lập repository với gitleaks và bắt đầu ghi nhật ký lỗi cho phần Troubleshooting & Reflection.
