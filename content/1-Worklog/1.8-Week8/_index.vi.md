---
title: "Worklog Tuần 8"
date: 2026-11-23
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Hiểu cách tối ưu chi phí EC2 bằng cách tự động tắt/bật Instance theo lịch với AWS Lambda và Amazon EventBridge.
* Biết gắn Tag để lọc tài nguyên và tạo IAM Role cho Lambda theo đúng quyền cần thiết.
* Biết gửi thông báo trạng thái tới Slack qua Incoming Webhook.
* Hiểu các dịch vụ AI của AWS: Amazon Polly (chuyển văn bản thành giọng nói), Amazon Rekognition (nhận diện đối tượng, khuôn mặt) và Amazon Lex (chatbot).
* Biết tích hợp các dịch vụ AI vào ứng dụng thông qua AWS CLI, SDK và Lambda.
* Thực hành các lab của workshop 022 và 056 để kiểm chứng kiến thức.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | - Tìm hiểu kiến trúc tối ưu chi phí EC2 bằng Lambda <br>&emsp; + Tự động tắt Instance ngoài giờ làm việc, bật lại khi cần để giảm chi phí <br>&emsp; + Lambda quét các Instance theo Tag và thông báo kết quả qua Slack <br> - **Thực hành:** Chuẩn bị môi trường <br>&emsp; + Tạo VPC, Security Group <br>&emsp; + Tạo EC2 Instance `lambda-lab-instance` <br>&emsp; + Tạo Incoming Webhook của Slack để nhận thông báo <br> - Tìm hiểu cách dùng Tag để nhóm tài nguyên <br>&emsp; + Gắn Tag `environment_auto = true` cho Instance cần tự động tắt/bật | 23/11/2026 | 23/11/2026 | <https://000022.awsfcaj.com/> |
| 3 | - Tìm hiểu IAM Role cho Lambda <br>&emsp; + Trusted entity là Lambda, gắn quyền `AmazonEC2FullAccess` và `CloudWatchFullAccessV2` <br>&emsp; + Lưu ý áp dụng nguyên tắc Least Privilege khi triển khai thực tế <br> - Tìm hiểu lập lịch cho Lambda <br>&emsp; + Rate-based schedule (dùng trong lab để dễ kiểm tra) so với Cron-based schedule (dùng trong thực tế, ví dụ bật 8h sáng, tắt 18h chiều từ thứ 2 đến thứ 6) <br> - **Thực hành:** Lambda tự động tắt/bật Instance <br>&emsp; + Tạo IAM Role `dc-common-lambda-role` <br>&emsp; + Tạo Lambda `dc-common-lambda-auto-stop` và `dc-common-lambda-auto-start` (Python) dùng boto3, đọc biến môi trường `environment_auto`, gửi thông báo Slack <br>&emsp; + Test bằng test event `instance-start`, `instance-stop`, kiểm tra trạng thái Instance và thông báo trên Slack <br>&emsp; + Dọn dẹp tài nguyên của workshop 022 | 24/11/2026 | 24/11/2026 | <https://000022.awsfcaj.com/> |
| 4 | - Tìm hiểu Amazon Polly <br>&emsp; + Chuyển văn bản thành giọng nói, chọn giọng đọc và ngôn ngữ <br>&emsp; + Speech Marks: thông tin thời điểm của từ/câu để đồng bộ với nội dung hiển thị <br> - **Thực hành:** Adding Speech Using Amazon Polly <br>&emsp; + Chuẩn bị môi trường và công cụ cần thiết <br>&emsp; + Khám phá Amazon Polly console <br>&emsp; + Tạo file âm thanh và Speech Marks bằng AWS CLI <br>&emsp; + Tạo giọng nói bằng AWS SDK for Java | 25/11/2026 | 25/11/2026 | <https://000056.awsfcaj.com/> |
| 5 | - Tìm hiểu Amazon Rekognition <br>&emsp; + Phát hiện đối tượng (label) trong ảnh <br>&emsp; + Nhận diện và so sánh khuôn mặt bằng Face Collection <br> - **Thực hành:** Adding Object Recognition Using Amazon Rekognition <br>&emsp; + Chuẩn bị môi trường <br>&emsp; + Phát hiện đối tượng trong ảnh bằng Rekognition <br>&emsp; + Nhận diện khuôn mặt <br>&emsp; + Trải nghiệm ứng dụng People Finder | 26/11/2026 | 26/11/2026 | <https://000056.awsfcaj.com/> |
| 6 | - Tìm hiểu Amazon Lex <br>&emsp; + Bot, Intent, Sample utterance, Slot và Slot type (ví dụ `AMAZON.City`) <br>&emsp; + Confirmation và Fulfillment bằng Lambda <br> - **Thực hành:** Adding a Chat Bot Using Amazon Lex <br>&emsp; + Triển khai ứng dụng TravelBuddy và các API <br>&emsp; + Tạo Lex bot, thêm slot `destinationCity`, `originCity`, `date` và các sample utterance <br>&emsp; + Tạo Lambda handler `TripSearchLexBot` (Node.js) để tìm chuyến bay, cập nhật bot dùng Lambda fulfillment <br>&emsp; + Publish bot và tích hợp vào website <br> - Làm các bài tập thử thách (challenge) và dọn dẹp tài nguyên của workshop 056 | 27/11/2026 | 27/11/2026 | <https://000056.awsfcaj.com/> |


### Kết quả đạt được tuần 8:

* Hiểu cách tối ưu chi phí EC2 bằng Lambda:
  * Dùng Tag `environment_auto` để chọn Instance cần tự động tắt/bật
  * Lambda dùng IAM Role riêng và gửi thông báo trạng thái qua Slack
  * Phân biệt Rate-based schedule (kiểm thử) và Cron-based schedule (thực tế)
* Hiểu và sử dụng được ba dịch vụ AI của AWS:
  * Amazon Polly: tạo giọng nói và Speech Marks bằng Console, CLI, SDK
  * Amazon Rekognition: phát hiện đối tượng và nhận diện khuôn mặt
  * Amazon Lex: xây dựng chatbot với Intent, Slot và Lambda fulfillment
* Biết tích hợp dịch vụ AI vào ứng dụng web Serverless (TravelBuddy) thông qua API Gateway và Lambda.
* Hoàn thành các lab workshop 022 (tối ưu chi phí EC2 bằng Lambda) và workshop 056 (Polly, Rekognition, Lex), dọn dẹp tài nguyên sau mỗi workshop.
