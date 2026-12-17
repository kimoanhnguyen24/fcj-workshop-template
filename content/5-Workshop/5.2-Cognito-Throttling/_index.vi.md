---
title: "Cognito + throttling"
date: 2026-12-12
weight: 3
chapter: false
pre: " <b> 5.2. </b> "
---


**Mục tiêu:** chỉ người dùng đăng nhập mới gọi được API; giới hạn tốc độ để chống lạm dụng và tốn tiền Comprehend. Kết quả: không token → **401**, có token → **200**.

#### Phần 1: Tạo User Pool và App Client

Console → **Cognito** → **Create user pool**:

- Application type: **Single-page application (SPA)** (không có client secret, hợp với web tĩnh ở Bước 5).
- Name your application: `sentiment-web-client`.
- Sign-in identifiers: **Email**.
- Self-registration: **Disable** (công cụ dành cho chủ shop).
- Required attributes: `email`.
- Return URL: tạm `http://localhost:3000` (đổi sang domain CloudFront ở Bước 5).
- **Create user directory**, sau đó đổi tên User Pool thành `sentiment-user-pool`.

Bật đăng nhập bằng mật khẩu để test: User Pool → **App clients** → `sentiment-web-client` → **Edit** → Authentication flows: tích `ALLOW_USER_PASSWORD_AUTH` và `ALLOW_REFRESH_TOKEN_AUTH` → Save.

Ghi lại **User pool ID** (`ap-southeast-1_xxxxxxxxx`) và **Client ID**.

![Tạo User Pool](/images/5-Workshop/step2/s2-01.png)

#### Phần 2: Tạo user để test

Mở **CloudShell** (đúng region) và chạy:

```bash
aws cognito-idp admin-create-user \
  --user-pool-id <USER_POOL_ID> \
  --username you@example.com \
  --user-attributes Name=email,Value=you@example.com Name=email_verified,Value=true \
  --message-action SUPPRESS --region ap-southeast-1

aws cognito-idp admin-set-user-password \
  --user-pool-id <USER_POOL_ID> \
  --username you@example.com \
  --password '<MAT_KHAU_MANH>' --permanent --region ap-southeast-1
```

`--permanent` là bắt buộc, nếu thiếu user sẽ kẹt ở trạng thái `FORCE_CHANGE_PASSWORD`. Kiểm tra: User Pool → **Users** → trạng thái **Confirmed**.

![Tạo user test](/images/5-Workshop/step2/s2-02.png)

#### Phần 3: Authorizer và gắn vào API

1. API Gateway → `sentiment-api` → **Authorizers** → **Create authorizer**: tên `cognito-authorizer`, type **Cognito**, chọn User Pool, Token source `Authorization`.
2. **Resources** → `POST /analyze` → **Method request** → Edit → Authorization = `cognito-authorizer`.
3. **Không** gắn authorizer vào `OPTIONS` (preflight CORS không mang token).
4. **Deploy API** → stage `prod`. Quên bước deploy là lỗi hay gặp nhất.

![Tạo authorizer](/images/5-Workshop/step2/s2-03.png)

#### Phần 4: Throttling

Throttling ở stage đã đặt ở Bước 1 (Rate 5, Burst 10), kiểm tra lại ở **Stages → prod → Stage details**. Tùy chọn: **Usage plans** → Rate 5, Burst 10, Quota 1.000 request/ngày → Add API stage `sentiment-api / prod` (không bắt buộc API key khi dùng Cognito Authorizer).

![Throttling ở stage](/images/5-Workshop/step2/s2-04.png)

#### Phần 5: Test 401 và 200 bằng PowerShell

```powershell
$URL = "https://<API_ID>.execute-api.ap-southeast-1.amazonaws.com/prod/analyze"
$body = @{ product_id = "P001"; text = "I love this product" } | ConvertTo-Json

# 5.1 Không token -> 401
try { Invoke-RestMethod -Method Post -Uri $URL -ContentType "application/json" -Body $body }
catch { "Status: " + $_.Exception.Response.StatusCode.value__ }

# 5.2 Lấy token (dùng IdToken, hết hạn sau 1 giờ)
$CLIENT_ID = "<CLIENT_ID>"
$auth = @{ AuthFlow = "USER_PASSWORD_AUTH"; ClientId = $CLIENT_ID
           AuthParameters = @{ USERNAME = "you@example.com"; PASSWORD = "<MAT_KHAU_MANH>" } } | ConvertTo-Json -Depth 3
$r = Invoke-RestMethod -Method Post -Uri "https://cognito-idp.ap-southeast-1.amazonaws.com/" `
  -ContentType "application/x-amz-json-1.1" `
  -Headers @{ "X-Amz-Target" = "AWSCognitoIdentityProviderService.InitiateAuth" } -Body $auth
$TOKEN = $r.AuthenticationResult.IdToken

# 5.3 Có token -> 200
Invoke-RestMethod -Method Post -Uri $URL -ContentType "application/json" -Headers @{ Authorization = $TOKEN } -Body $body

# 5.4 Throttling (tùy chọn): sẽ thấy xen kẽ 200 và 429
1..30 | % { try { Invoke-RestMethod -Method Post -Uri $URL -ContentType "application/json" `
  -Headers @{ Authorization = $TOKEN } -Body $body | Out-Null; "200" } catch { $_.Exception.Response.StatusCode.value__ } }
```

> [!WARNING]
> Dùng **IdToken** (không phải AccessToken) vì authorizer không khai báo scope. Không lưu mật khẩu hay token vào repo/báo cáo.

![Không token trả 401](/images/5-Workshop/step2/s2-05.png)
![Có token trả 200](/images/5-Workshop/step2/s2-06.png)

#### Kết quả cần có

- [x] Gọi không token trả 401, có token trả 200.
- [x] Throttling stage Rate 5 / Burst 10 (có 429 khi gọi dồn dập).
