---
title: "Worklog Tuần 12"
date: 2026-12-14
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12:

* Xây dựng batch pipeline xử lý tệp CSV: presigned URL, S3 Event, SQS + DLQ, Lambda `batch` gọi `BatchDetectSentiment`.
* Đảm bảo xử lý idempotent, bỏ qua và ghi log dòng lỗi.
* Xây dựng các API đọc dữ liệu: danh sách review theo cảm xúc/sản phẩm, thống kê theo sản phẩm và xu hướng theo ngày.
* Xây dựng frontend web tĩnh (đăng nhập, nhập review, upload CSV, biểu đồ) và phát hành qua S3 + CloudFront (OAC).

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | - **Bước 3: Batch pipeline (1/2)** <br>&emsp; + Tạo API `/upload-url` trả về presigned URL để tải CSV lên S3 <br>&emsp; + Tạo S3 bucket upload với Block Public Access và mã hóa SSE <br>&emsp; + Cấu hình S3 Event gửi vào hàng đợi SQS, kèm Dead-Letter Queue (`maxReceiveCount` = 3) | 14/12/2026 | 14/12/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html> |
| 3 | - **Bước 3: Batch pipeline (2/2)** <br>&emsp; + Viết Lambda `batch`: đọc CSV, kiểm tra từng dòng, gom thành nhóm 25 văn bản và gọi `BatchDetectSentiment` <br>&emsp; + Ghi DynamoDB bằng batch write <br>&emsp; + Xử lý idempotent (chạy lại không tạo bản ghi trùng), bỏ qua dòng lỗi và ghi log dòng lỗi <br> - **Thực hành:** Kiểm thử với CSV đúng, CSV thiếu cột, text rỗng, text quá 5.000 byte | 15/12/2026 | 15/12/2026 | <https://docs.aws.amazon.com/comprehend/latest/APIReference/API_BatchDetectSentiment.html> |
| 4 | - **Bước 4: API đọc dữ liệu** <br>&emsp; + `GET /reviews?sentiment=NEGATIVE&product_id=...` truy vấn qua GSI <br>&emsp; + `GET /stats/products`: số review và tỉ lệ cảm xúc theo sản phẩm <br>&emsp; + `GET /stats/trend?days=30`: xu hướng cảm xúc theo ngày <br> - Kiểm thử các API bằng `curl` với token Cognito | 16/12/2026 | 16/12/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.html> |
| 5 | - **Bước 5: Frontend (1/2)** <br>&emsp; + Tạo web tĩnh (HTML/JS thuần hoặc React): đăng nhập Cognito, form nhập review, upload CSV bằng presigned URL <br>&emsp; + Bảng review tiêu cực và biểu đồ theo sản phẩm, xu hướng bằng Chart.js | 17/12/2026 | 17/12/2026 | <https://www.chartjs.org/docs/latest/> |
| 6 | - **Bước 5: Frontend (2/2)** <br>&emsp; + Đưa web lên S3 (private), phân phối qua CloudFront với Origin Access Control (OAC) <br>&emsp; + Đổi CORS của API từ `*` sang domain CloudFront <br> - **Thực hành:** Kiểm thử toàn bộ luồng trên giao diện web <br> - Tổng kết tuần, cập nhật nhật ký lỗi | 18/12/2026 | 18/12/2026 | <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html> |


### Kết quả đạt được tuần 12:

* Xây dựng xong batch pipeline: S3 presigned URL → S3 Event → SQS (kèm DLQ) → Lambda `batch` → DynamoDB.
* Xử lý idempotent, bỏ qua và ghi log được các dòng lỗi (thiếu cột, text rỗng, text vượt 5.000 byte).
* Hoàn thành 3 API đọc dữ liệu (`/reviews`, `/stats/products`, `/stats/trend`) bằng truy vấn GSI, không cần Athena hay QuickSight.
* Hoàn thành frontend web tĩnh và phát hành qua S3 (private) + CloudFront (OAC); CORS giới hạn theo domain CloudFront.
* Tiếp tục cập nhật nhật ký lỗi cho phần Troubleshooting & Reflection.
