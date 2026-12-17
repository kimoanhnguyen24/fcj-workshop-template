---
title: "Chuẩn bị"
date: 2026-12-12
weight: 1
chapter: false
pre: " <b> 5.0. </b> "
---


**Mục tiêu:** có môi trường làm việc an toàn, kiểm soát được chi phí và có tiêu chí thành công đo được trước khi viết code.

#### 0.1 Cài công cụ

Cài **Python 3.12**, **Git**, **AWS CLI v2**, **SAM CLI**. Kiểm tra:

```bash
python --version
git --version
aws --version
sam --version
```

> Phần lớn workshop làm trên AWS Console và CloudShell, nên máy cá nhân chỉ cần Git, PowerShell (hoặc curl) và k6 ở Bước 8.

#### 0.2 Bảo mật tài khoản AWS

**0.2.1 Bật MFA cho root user**

1. Đăng nhập bằng root user → góc trên phải chọn tên tài khoản → **Security credentials**.
2. **Multi-factor authentication (MFA)** → **Assign MFA device** → chọn Authenticator app, quét mã QR, nhập 2 mã liên tiếp.

![Bật MFA cho root](/images/5-Workshop/step0/s0-01.png)

**0.2.2 Tạo tài khoản làm việc hằng ngày (IAM Identity Center hoặc IAM user)**

Không dùng root để làm việc. Tạo user trong **IAM Identity Center** (khuyến nghị) và gán quyền quản trị cho lab, sau đó đăng nhập bằng cổng AWS access portal của bạn.

![Tạo user Identity Center](/images/5-Workshop/step0/s0-02.png)
![Đăng nhập bằng access portal](/images/5-Workshop/step0/s0-03.png)

#### 0.3 Chọn region và kiểm tra Comprehend

1. Chọn region **Asia Pacific (Singapore) ap-southeast-1** ở góc trên phải Console.
2. Mở **Amazon Comprehend**, thử **Real-time analysis** với một câu tiếng Anh để chắc chắn dịch vụ khả dụng.

![Chọn region](/images/5-Workshop/step0/s0-04.png)
![Comprehend ở ap-southeast-1](/images/5-Workshop/step0/s0-05.png)
![Thử phân tích cảm xúc](/images/5-Workshop/step0/s0-06.png)

**Giới hạn tiếng Việt:** Comprehend Sentiment không hỗ trợ tiếng Việt, vì vậy dữ liệu mẫu trong workshop bằng tiếng Anh. Ghi rõ giới hạn này vào báo cáo.

![Danh sách ngôn ngữ được hỗ trợ](/images/5-Workshop/step0/s0-07.png)

#### 0.4 Tạo AWS Budget

1. **Billing and Cost Management** → **Budgets** → **Create budget** → **Cost budget**.
2. Amount: **10 USD/tháng**; thêm cảnh báo ở **50%** và **80%** (Actual), tùy chọn 100% (Forecasted), gửi email.

![Tạo Budget 10 USD](/images/5-Workshop/step0/s0-08.png)

#### 0.5 Problem statement và tiêu chí thành công

**Problem statement.** Chủ shop nhỏ đọc review thủ công nên dễ bỏ sót review tiêu cực và không thấy xu hướng. Hệ thống tự động phân tích cảm xúc, cảnh báo sớm và hiển thị xu hướng với chi phí thấp.

**Tiêu chí thành công:**

- `/analyze` phản hồi dưới **2 giây** (p95).
- Xử lý CSV **1.000 review dưới 1 phút**.
- Có **email cảnh báo** khi tỉ lệ review tiêu cực vượt ngưỡng.
- Chi phí vận hành dưới **10 USD/tháng** (ước tính 4–5 USD).

#### 0.6 Repo, `.gitignore`, troubleshooting log, quét secret

```bash
git init sentiment-app && cd sentiment-app
mkdir -p docs src tests .github/workflows
touch docs/troubleshooting-log.md
```

`.gitignore`:

```
__pycache__/
*.pyc
.pytest_cache/
*.zip
*.csv
*.pem
.env
trust.json
dash.json
docs/screenshots/
```

`docs/troubleshooting-log.md` ghi mỗi sự cố theo mẫu: **Hiện tượng → Nguyên nhân → Cách phát hiện → Cách xử lý**.

Quét secret bằng **gitleaks** (chạy trong GitHub Actions ở [Bước 7](../5.7-cicd/), có thể chạy local):

```bash
gitleaks detect --source . -v
```

#### Kết quả cần có

- [x] MFA root bật, đăng nhập bằng user thường.
- [x] Region ap-southeast-1, Comprehend dùng được.
- [x] Budget 10 USD với cảnh báo 50% / 80%.
- [x] Repo có `.gitignore`, `docs/troubleshooting-log.md`, gitleaks.
