---
title: "Worklog Tuần 9"
date: 2026-11-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Nắm kiến trúc ứng dụng Serverless hoàn chỉnh theo hướng microservices (workshop 066 - Theme Park).
* Biết dùng AWS SAM để đóng gói và triển khai hạ tầng Serverless (DynamoDB, Lambda, API Gateway).
* Hiểu cách host Front-end (Vue.js PWA) với AWS Amplify Console và CodeCommit.
* Hiểu cách truyền dữ liệu thời gian thực tới Front-end bằng SNS, Lambda và AWS IoT topic.
* Hiểu cách xử lý ảnh bằng Lambda Layer (OpenCV), kích hoạt qua S3 event.
* Ôn tập và củng cố AWS Step Functions (workshop 047): Task, Choice, Retry, Catch, Parallel, Pause/Resume.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | - Tìm hiểu kiến trúc workshop 066 <br>&emsp; + Ứng dụng công viên giải trí: Front-end Vue.js (PWA) trên Amplify Console, Back-end gồm các dịch vụ Serverless nhỏ <br> - Tìm hiểu AWS SAM <br>&emsp; + Framework mã nguồn mở giúp triển khai hạ tầng Serverless bằng template, `sam package` và `sam deploy` <br> - **Thực hành:** Chuẩn bị và triển khai ứng dụng mẫu <br>&emsp; + Tạo VS Code instance (EC2) và CodeCommit repository `theme-park-frontend` <br>&emsp; + Front-end Deployment: đẩy mã nguồn lên CodeCommit, tạo pipeline triển khai liên tục bằng Amplify Console | 30/11/2026 | 30/11/2026 | <https://000066.awsfcaj.com/> |
| 3 | - Tìm hiểu Back-end của ứng dụng mẫu <br>&emsp; + Bảng DynamoDB chứa thông tin các trò chơi, Lambda quét bảng, API Gateway tạo endpoint HTTP công khai <br> - **Thực hành:** Backend Deployment <br>&emsp; + Tạo S3 bucket `theme-park-sam-deploys-[accountid]` để SAM upload mã nguồn <br>&emsp; + Triển khai hạ tầng bằng SAM (stack `theme-park-ride-times`) <br>&emsp; + Nạp dữ liệu vào bảng DynamoDB và kiểm tra cấu hình <br>&emsp; + Cập nhật cấu hình Front-end để gọi API Gateway và hiển thị danh sách trò chơi | 01/12/2026 | 01/12/2026 | <https://000066.awsfcaj.com/> |
| 4 | - Tìm hiểu hệ thống thời gian chờ trò chơi theo thời gian thực <br>&emsp; + Hệ thống Traffic & Flow Controllers công bố thời gian chờ lên SNS topic <br>&emsp; + Lambda nhận message, lưu bản ghi mới nhất vào DynamoDB và chuyển tiếp tới AWS IoT topic <br>&emsp; + Front-end nhận dữ liệu qua IoT topic, trạng thái ban đầu lấy từ DynamoDB <br> - **Thực hành:** Implement ride times system <br>&emsp; + Thiết lập biến môi trường (Region, Account ID, IoT endpoint) <br>&emsp; + Triển khai Back-end bằng SAM <br>&emsp; + Cập nhật Front-end để nhận thời gian chờ theo thời gian thực | 02/12/2026 | 02/12/2026 | <https://000066.awsfcaj.com/> |
| 5 | - Tìm hiểu tính năng xử lý ảnh trên trò chơi <br>&emsp; + Chroma key (tách phông xanh) bằng thư viện OpenCV (Python) <br>&emsp; + Lambda Layer: đóng gói thư viện biên dịch sẵn cho Amazon Linux 2 <br>&emsp; + Dùng nhiều runtime khác nhau (Python và Node.js) cho các tác vụ khác nhau <br> - **Thực hành:** On-ride photo processing <br>&emsp; + Tạo Lambda Layer `python-opencv-37` <br>&emsp; + Tạo Lambda Chroma Key và Lambda Photo-Compositing <br>&emsp; + Tạo Lambda `theme-park-photos-postprocess` với trigger S3 (final bucket), lưu thông tin ảnh vào DynamoDB và gửi thông báo tới IoT topic | 03/12/2026 | 03/12/2026 | <https://000066.awsfcaj.com/> |
| 6 | - **Thực hành:** Feature Testing <br>&emsp; + Chụp ảnh trên ứng dụng, kiểm tra ảnh ghép và thông báo thời gian thực <br> - Dọn dẹp tài nguyên workshop 066 <br>&emsp; + Xóa S3 bucket, CloudFormation stack, Lambda, CodeCommit repository, Amplify app <br> - Ôn tập workshop 047 (AWS Step Functions) <br>&emsp; + Xem lại các state Task, Choice, Parallel, cơ chế Pause/Resume, Retry và Catch <br>&emsp; + Làm lại nhanh các bước dùng CloudShell, SAM và state machine để củng cố kiến thức <br>&emsp; + Dọn dẹp tài nguyên workshop 047 | 04/12/2026 | 04/12/2026 | <https://000066.awsfcaj.com/> <br> <https://000047.awsfcaj.com/> |


### Kết quả đạt được tuần 9:

* Nắm kiến trúc ứng dụng Serverless hoàn chỉnh:
  * Front-end Vue.js (PWA) host bằng Amplify Console với CodeCommit
  * Back-end gồm DynamoDB, Lambda, API Gateway triển khai bằng AWS SAM
* Hiểu cách đẩy dữ liệu thời gian thực tới Front-end: SNS, Lambda, DynamoDB và AWS IoT topic.
* Biết dùng Lambda Layer (OpenCV) và S3 event trigger để xây dựng quy trình xử lý ảnh nhiều bước.
* Củng cố kiến thức Step Functions: Task, Choice, Parallel, Pause/Resume, Retry và Catch.
* Hoàn thành lab workshop 066 (Theme Park) và ôn tập workshop 047, dọn dẹp tài nguyên sau khi hoàn thành.
