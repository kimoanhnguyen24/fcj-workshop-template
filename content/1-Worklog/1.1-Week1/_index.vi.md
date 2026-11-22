---
title: "Worklog Tuần 1"
date: 2026-10-05
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu tuần 1:

* Hiểu cơ chế AWS Free Tier hiện hành: mô hình credit (tối đa $200), hai lựa chọn Free plan và Paid plan, hai hình thức đăng ký (mới và nâng cao).
* Tạo tài khoản AWS, nhận $100 credit khi đăng ký và bảo mật tài khoản (MFA/passkey, admin user, AWS Budgets).
* Hoàn thành 5 nhiệm vụ "Explore AWS" để nhận thêm tối đa $100 credit: EC2, Bedrock, Budgets, Lambda, RDS.
* Nắm các dịch vụ dễ làm hao credit cần tránh trên Free plan, đọc FAQ và roadmap học AWS với Free Tier.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --------- | ------------ | --------------- | ------------------ |
| 2   | - Tìm hiểu AWS Free Tier: những thay đổi 2025–2026 <br>&emsp; + Mô hình credit thay cho Free Tier 12 tháng cũ <br>&emsp; + Chỉ áp dụng cho tài khoản tạo từ 15/07/2025 trở đi <br>&emsp; + Tối đa $200 credit: $100 khi đăng ký và tối đa $100 từ 5 hoạt động (mỗi hoạt động $20) <br>&emsp; + Hơn 30 dịch vụ Always Free <br>&emsp; + Hai cách đăng ký: "Sign up for AWS (new)" và "Sign up for AWS (advanced)" | 05/10/2026 | 05/10/2026 | <https://000001.awsfcaj.com/> |
| 3   | - So sánh chi tiết Free plan và Paid plan <br>&emsp; + Free plan: không phát sinh phí, dùng tối đa 6 tháng, giới hạn một số dịch vụ <br>&emsp; + Paid plan: truy cập đầy đủ dịch vụ, tính phí theo giá chuẩn sau khi hết credit <br> - Xác định plan phù hợp để học tập | 06/10/2026 | 06/10/2026 | <https://000001.awsfcaj.com/> |
| 4   | - Tạo tài khoản AWS để nhận $100 credit đầu tiên <br> - **Thực hành (Lab Account Creation & Free Tier):** <br>&emsp; + Đăng ký tài khoản <br>&emsp; + Bật MFA/passkey <br>&emsp; + Tạo admin user <br>&emsp; + Thiết lập AWS Budgets | 07/10/2026 | 07/10/2026 | <https://000001.awsfcaj.com/> |
| 5   | - **Thực hành nhiệm vụ "Explore AWS" (1/2):** <br>&emsp; + Task 1: Launch EC2 instance (instance `Test Instance`, key pair `first-kp`, `.pem`), sau đó terminate instance <br>&emsp; + Task 2: Amazon Bedrock Playground (model Claude 3 Haiku, gửi use case, viết prompt và chạy thử) <br>&emsp; + Nếu Bedrock báo lỗi: tạo AWS Support case (Account Activation / Bedrock Allowlisting) | 08/10/2026 | 08/10/2026 | <https://000001.awsfcaj.com/> |
| 6   | - **Thực hành nhiệm vụ "Explore AWS" (2/2):** <br>&emsp; + Task 3: Thiết lập cost budget với AWS Budgets <br>&emsp; + Task 4: Tạo web app bằng AWS Lambda (blueprint "Getting started with Lambda HTTP"), sau đó xóa function <br>&emsp; + Task 5: Tạo database Amazon RDS (Easy create, Aurora PostgreSQL Compatible), sau đó xóa instance và cluster <br> - Kiểm tra credit trong Billing Console | 09/10/2026 | 09/10/2026 | <https://000001.awsfcaj.com/> |
| 7   | - Tìm hiểu cách kích hoạt các tính năng nâng cao <br> - Đọc danh sách dịch vụ cần tránh trên Free plan để không hao credit <br> - Đọc FAQ giải đáp thắc mắc <br> - Đọc roadmap học AWS 6 tháng với Free Tier và lập kế hoạch học tiếp | 10/10/2026 | 10/10/2026 | <https://000001.awsfcaj.com/> |

### Kết quả đạt được trong tuần 1:

- Hiểu mô hình AWS Free Tier hiện hành:

  - Mô hình credit thay cho Free Tier 12 tháng cũ, áp dụng cho tài khoản tạo từ 15/07/2025
  - Tối đa $200 credit ($100 khi đăng ký và tối đa $100 từ 5 hoạt động)
  - Hơn 30 dịch vụ Always Free

- Phân biệt được Free plan và Paid plan, biết cách chọn plan phù hợp với mục đích học tập.

- Nắm được hai hình thức đăng ký AWS: đăng ký mới (đăng nhập Google, GitHub, Apple hoặc Amazon, tổ chức tài nguyên theo project, có giới hạn chi tiêu) và đăng ký nâng cao (root user, toàn quyền kiểm soát).

- Tạo thành công tài khoản AWS và nhận $100 credit đăng ký, đồng thời thiết lập bảo mật cơ bản:

  - MFA/passkey
  - Admin user
  - AWS Budgets để theo dõi chi phí

- Hoàn thành 5 nhiệm vụ "Explore AWS" và dọn dẹp tài nguyên sau mỗi nhiệm vụ:

  - EC2: tạo instance với key pair, sau đó terminate
  - Bedrock: dùng model Claude 3 Haiku trong Playground
  - Budgets: tạo cost budget và nhận thông báo qua email
  - Lambda: tạo web app từ blueprint HTTP, sau đó xóa function
  - RDS: tạo database Aurora PostgreSQL Compatible, sau đó xóa instance và cluster

- Biết cách kiểm tra credit trong Billing Console và cách tạo AWS Support case khi nhiệm vụ Bedrock báo lỗi chưa được cấp quyền truy cập model.

- Nắm được các dịch vụ cần tránh trên Free plan, tham khảo FAQ và có roadmap học AWS với Free Tier cho các tuần tiếp theo.