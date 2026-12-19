---
title: "Worklog Tuần 7"
date: 2026-11-09
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Hiểu khái niệm điều phối dịch vụ (Service Orchestration) và vai trò của AWS Step Functions.
* Nắm các loại state trong Step Functions: Task, Choice, Parallel và cơ chế Pause/Resume bằng `waitForTaskToken`.
* Biết cách xử lý lỗi trong workflow bằng Retry và Catch.
* Hiểu AWS CloudFormation, cách mô tả hạ tầng bằng template (Infrastructure as Code).
* Nắm các tính năng nâng cao của CloudFormation: Custom Resources, Mappings, StackSets, Drift Detection.
* Thực hành các lab của workshop 047 và 037 để kiểm chứng kiến thức.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | - Tìm hiểu Service Orchestration <br>&emsp; + Điều phối nhiều dịch vụ thành một workflow thay vì để các dịch vụ gọi chéo nhau <br>&emsp; + Lợi ích của việc dùng AWS Step Functions (state machine, trực quan hóa, gỡ lỗi, kiểm toán) <br> - Tìm hiểu Business domain và chi tiết Workflow của workshop 047 <br> - **Thực hành:** Chuẩn bị môi trường <br>&emsp; + Tạo Cloud9 Instance <br>&emsp; + Tạo các sample service (hai dịch vụ viết bằng Lambda) <br>&emsp; + Test sample service: Account Application và Data Checking | 09/11/2026 | 09/11/2026 | <https://000047.awsfcaj.com/> |
| 3 | - Tìm hiểu AWS Step Functions <br>&emsp; + State machine và ngôn ngữ Amazon States Language <br>&emsp; + Task state dùng để gọi Lambda Function <br> - Tìm hiểu quyền cho state machine <br>&emsp; + State machine cần IAM Role có quyền gọi Lambda <br> - Tìm hiểu State Input/Output <br>&emsp; + Cách dữ liệu truyền giữa các state, lọc và biến đổi input/output <br> - Tìm hiểu Choice state <br>&emsp; + Rẽ nhánh logic theo điều kiện trên dữ liệu <br> - **Thực hành:** Dispatch Service <br>&emsp; + Khởi tạo workflow và kiểm tra bằng Step Functions console <br>&emsp; + Cập nhật workflow dùng Task state <br>&emsp; + Xóa state machine cũ, cập nhật SAM template để cấp quyền, kiểm tra lại <br>&emsp; + Cập nhật State Input/Output và thêm Choice state, kiểm tra workflow | 10/11/2026 | 10/11/2026 | <https://000047.awsfcaj.com/> |
| 4 | - Tìm hiểu Pause/Resume trong workflow <br>&emsp; + Cơ chế token và callback với `waitForTaskToken` <br>&emsp; + Dừng workflow để chờ một tiến trình bên ngoài hoàn thành <br> - Tìm hiểu xử lý lỗi <br>&emsp; + Retry: thử lại khi gặp lỗi tạm thời <br>&emsp; + Catch: bắt lỗi và chuyển sang nhánh xử lý khác <br> - Tìm hiểu Parallel state <br>&emsp; + Chạy nhiều nhánh song song trong cùng một workflow <br> - **Thực hành:** Improve Workflow <br>&emsp; + Kích hoạt workflow, thêm bước tạm dừng chờ kiểm tra hoàn tất, hoàn thiện workflow <br>&emsp; + Thêm Retry và Catch, kiểm tra các trường hợp lỗi <br>&emsp; + Cập nhật workflow dùng Parallel state, kiểm tra kết quả <br>&emsp; + Dọn dẹp tài nguyên của workshop 047 | 11/11/2026 | 11/11/2026 | <https://000047.awsfcaj.com/> |
| 5 | - Tìm hiểu AWS CloudFormation <br>&emsp; + Infrastructure as Code, mô tả tài nguyên bằng template, tạo và quản lý theo stack <br>&emsp; + CloudFormation miễn phí, chỉ trả phí cho tài nguyên được tạo ra <br> - Tìm hiểu AWS CloudShell <br>&emsp; + Shell trên trình duyệt, đã tích hợp sẵn AWS CLI <br>&emsp; + Tự kế thừa quyền IAM của người dùng đang đăng nhập, không cần cấu hình VPC/Subnet như Cloud9 <br> - **Thực hành:** Chuẩn bị và CloudFormation cơ bản <br>&emsp; + Tạo IAM User phục vụ workshop <br>&emsp; + Mở CloudShell <br>&emsp; + Viết CloudFormation template đầu tiên và tạo stack | 12/11/2026 | 12/11/2026 | <https://000037.awsfcaj.com/> |
| 6 | - Tìm hiểu Custom Resources <br>&emsp; + Dùng Lambda để thực hiện logic mà CloudFormation chưa hỗ trợ sẵn <br> - Tìm hiểu Mappings và StackSets <br>&emsp; + Mappings: tra cứu giá trị theo điều kiện như Region <br>&emsp; + StackSets: triển khai một template lên nhiều Region hoặc nhiều account <br> - Tìm hiểu Drift Detection <br>&emsp; + Phát hiện tài nguyên bị thay đổi thủ công so với template ban đầu <br> - **Thực hành:** Advanced CloudFormation <br>&emsp; + Tạo Lambda Function cho Custom Resource, tạo stack và kết nối vào EC2 Instance <br>&emsp; + Thực hành Mappings và StackSets <br>&emsp; + Thực hành Drift Detection <br>&emsp; + Dọn dẹp tài nguyên của workshop 037 | 13/11/2026 | 13/11/2026 | <https://000037.awsfcaj.com/> |


### Kết quả đạt được tuần 7:

* Hiểu Service Orchestration và cách AWS Step Functions điều phối các dịch vụ:
  * Task state gọi Lambda, Choice state rẽ nhánh, Parallel state chạy song song
  * Pause/Resume bằng `waitForTaskToken` để chờ tiến trình bên ngoài
  * Retry và Catch để xử lý lỗi trong workflow
* Biết dùng Step Functions console để trực quan hóa, gỡ lỗi và kiểm tra workflow.
* Hiểu AWS CloudFormation và cách mô tả, tạo, quản lý hạ tầng bằng template theo stack.
* Nắm các tính năng nâng cao: Custom Resources, Mappings, StackSets và Drift Detection.
* Biết dùng AWS CloudShell thay cho Cloud9 để thực hành nhanh và an toàn hơn.
* Hoàn thành các lab workshop 047 (Step Functions) và workshop 037 (CloudFormation), dọn dẹp tài nguyên sau mỗi workshop.