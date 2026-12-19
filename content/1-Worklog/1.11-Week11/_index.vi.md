---
title: "Worklog Tuần 11"
date: 2026-12-07
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Hỗ trợ review tiếng Việt cho **Hệ thống phân tích review khách hàng**: nhận diện ngôn ngữ và dịch sang tiếng Anh bằng Amazon Translate trước khi phân tích cảm xúc.
* Viết unit test cho Lambda `analyze` và kiểm thử cục bộ bằng AWS SAM CLI.
* Xây dựng cơ chế cảnh báo qua email khi tỉ lệ review tiêu cực vượt ngưỡng (EventBridge Scheduler, Lambda `alert`, Amazon SNS).
* Thiết lập giám sát: CloudWatch Alarms, CloudWatch Dashboard và AWS X-Ray; đo lại các tiêu chí thành công.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | - **Hỗ trợ review tiếng Việt** <br>&emsp; + Gọi `DetectDominantLanguage` để nhận diện ngôn ngữ của review <br>&emsp; + Nếu không phải tiếng Anh, gọi `TranslateText` của Amazon Translate để dịch sang tiếng Anh rồi mới gọi `DetectSentiment` <br>&emsp; + Lưu cả văn bản gốc, văn bản đã dịch và mã ngôn ngữ vào DynamoDB <br>&emsp; + Cập nhật IAM policy của Lambda theo nguyên tắc đặc quyền tối thiểu (chỉ thêm `translate:TranslateText`, `comprehend:DetectDominantLanguage`) | 07/12/2026 | 07/12/2026 | <https://docs.aws.amazon.com/translate/latest/dg/what-is.html> |
| 3 | - **Kiểm thử** <br>&emsp; + Viết unit test bằng `pytest`, giả lập Comprehend, Translate và DynamoDB bằng `botocore.stub.Stubber` <br>&emsp; + Kiểm thử các trường hợp: đầu vào rỗng, văn bản quá 5.000 byte, review tiếng Việt, review tiếng Anh <br>&emsp; + Chạy thử cục bộ bằng `sam local invoke` và `sam local start-api` <br> - Ghi các lỗi gặp phải vào `docs/troubleshooting-log.md` | 08/12/2026 | 08/12/2026 | <https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-local.html> |
| 4 | - **Cảnh báo review tiêu cực** <br>&emsp; + Tạo SNS topic và đăng ký email nhận thông báo <br>&emsp; + Viết Lambda `alert`: truy vấn GSI `sentiment` + `created_at` để đếm review tiêu cực trong 24 giờ gần nhất, tính tỉ lệ và gửi SNS khi vượt ngưỡng <br>&emsp; + Dùng EventBridge Scheduler chạy Lambda `alert` mỗi giờ <br> - **Thực hành:** Nạp review tiêu cực mẫu để kiểm tra email cảnh báo | 09/12/2026 | 09/12/2026 | <https://docs.aws.amazon.com/sns/latest/dg/welcome.html> |
| 5 | - **Giám sát** <br>&emsp; + Bật X-Ray tracing cho Lambda và API Gateway trong template SAM (`Tracing: Active`) <br>&emsp; + Tạo CloudWatch Alarms cho lỗi Lambda, lỗi 5XX của API Gateway và độ trễ p95 của `/analyze` vượt 2 giây <br>&emsp; + Tạo CloudWatch Dashboard theo dõi số request, lỗi, độ trễ và số lần gọi Comprehend | 10/12/2026 | 10/12/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html> |
| 6 | - Đo lại tiêu chí thành công: thời gian phản hồi `/analyze` (kể cả khi phải dịch), xem trace trên X-Ray để tìm bước chậm nhất <br> - Kiểm tra chi phí phát sinh trong Cost Explorer và AWS Budgets <br> - Tìm hiểu trước presigned URL của S3, SQS và Dead-Letter Queue để chuẩn bị cho batch pipeline tuần sau <br> - Tổng kết tuần, cập nhật nhật ký lỗi | 11/12/2026 | 11/12/2026 | <https://docs.aws.amazon.com/xray/latest/devguide/aws-xray.html> |


### Kết quả đạt được tuần 11:

* Lambda `analyze` xử lý được review tiếng Việt: nhận diện ngôn ngữ, dịch sang tiếng Anh bằng Amazon Translate rồi phân tích cảm xúc; lưu cả văn bản gốc và bản dịch.
* Có bộ unit test cho Lambda `analyze` (đầu vào rỗng, quá 5.000 byte, tiếng Việt, tiếng Anh) và chạy thử cục bộ được bằng SAM CLI.
* Hoàn thành cảnh báo email khi tỉ lệ review tiêu cực vượt ngưỡng: EventBridge Scheduler → Lambda `alert` → SNS.
* Thiết lập được giám sát bằng X-Ray, CloudWatch Alarms và CloudWatch Dashboard; `/analyze` vẫn đạt tiêu chí phản hồi dưới 2 giây.
* Nắm trước kiến thức về presigned URL, SQS và DLQ để xây dựng batch pipeline ở tuần 12.
