---
title: "Cognito + Throttling"
date: 2026-12-12
weight: 3
chapter: false
pre: " <b> 5.2. </b> "
---


**Goal:** only signed-in users can call the API; rate-limit requests to prevent abuse and excessive Comprehend costs. Result: no token → **401**, with token → **200**.

#### Part 1: Create User Pool and App Client

Console → **Cognito** → **Create user pool**:

- Application type: **Single-page application (SPA)** (no client secret, suitable for the static web app in Step 5).
- Name your application: `sentiment-web-client`.
- Sign-in identifiers: **Email**.
- Self-registration: **Disable** (tool intended for shop owners).
- Required attributes: `email`.
- Return URL: temporarily `http://localhost:3000` (switch to the CloudFront domain in Step 5).
- **Create user directory**, then rename the User Pool to `sentiment-user-pool`.

Enable password-based sign-in for testing: User Pool → **App clients** → `sentiment-web-client` → **Edit** → Authentication flows: check `ALLOW_USER_PASSWORD_AUTH` and `ALLOW_REFRESH_TOKEN_AUTH` → Save.

Note down the **User pool ID** (`ap-southeast-1_xxxxxxxxx`) and **Client ID**.

![Create User Pool](/images/5-Workshop/step2/s2-01.png)

#### Part 2: Create a test user

Open **CloudShell** (in the right region) and run:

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

`--permanent` is required; if omitted, the user will be stuck in `FORCE_CHANGE_PASSWORD` status. Verify: User Pool → **Users** → status **Confirmed**.

![Create test user](/images/5-Workshop/step2/s2-02.png)

#### Part 3: Authorizer and attach to API

1. API Gateway → `sentiment-api` → **Authorizers** → **Create authorizer**: name `cognito-authorizer`, type **Cognito**, select the User Pool, Token source `Authorization`.
2. **Resources** → `POST /analyze` → **Method request** → Edit → Authorization = `cognito-authorizer`.
3. Do **not** attach the authorizer to `OPTIONS` (CORS preflight requests do not carry a token).
4. **Deploy API** → stage `prod`. Forgetting the deploy step is the most common mistake.

![Create authorizer](/images/5-Workshop/step2/s2-03.png)

#### Part 4: Throttling

Stage throttling was configured in Step 1 (Rate 5, Burst 10); double-check it in **Stages → prod → Stage details**. Optional: **Usage plans** → Rate 5, Burst 10, Quota 1,000 requests/day → Add API stage `sentiment-api / prod` (an API key is not required when using a Cognito Authorizer).

![Stage throttling](/images/5-Workshop/step2/s2-04.png)

#### Part 5: Test 401 and 200 with PowerShell

```powershell
$URL = "https://<API_ID>.execute-api.ap-southeast-1.amazonaws.com/prod/analyze"
$body = @{ product_id = "P001"; text = "I love this product" } | ConvertTo-Json

# 5.1 No token -> 401
try { Invoke-RestMethod -Method Post -Uri $URL -ContentType "application/json" -Body $body }
catch { "Status: " + $_.Exception.Response.StatusCode.value__ }

# 5.2 Get token (use IdToken, expires after 1 hour)
$CLIENT_ID = "<CLIENT_ID>"
$auth = @{ AuthFlow = "USER_PASSWORD_AUTH"; ClientId = $CLIENT_ID
           AuthParameters = @{ USERNAME = "you@example.com"; PASSWORD = "<MAT_KHAU_MANH>" } } | ConvertTo-Json -Depth 3
$r = Invoke-RestMethod -Method Post -Uri "https://cognito-idp.ap-southeast-1.amazonaws.com/" `
  -ContentType "application/x-amz-json-1.1" `
  -Headers @{ "X-Amz-Target" = "AWSCognitoIdentityProviderService.InitiateAuth" } -Body $auth
$TOKEN = $r.AuthenticationResult.IdToken

# 5.3 With token -> 200
Invoke-RestMethod -Method Post -Uri $URL -ContentType "application/json" -Headers @{ Authorization = $TOKEN } -Body $body

# 5.4 Throttling (optional): you will see a mix of 200 and 429
1..30 | % { try { Invoke-RestMethod -Method Post -Uri $URL -ContentType "application/json" `
  -Headers @{ Authorization = $TOKEN } -Body $body | Out-Null; "200" } catch { $_.Exception.Response.StatusCode.value__ } }
```

> [!WARNING]
> Use **IdToken** (not AccessToken) because the authorizer does not declare a scope. Do not store passwords or tokens in the repo/report.

![No token returns 401](/images/5-Workshop/step2/s2-05.png)
![With token returns 200](/images/5-Workshop/step2/s2-06.png)

#### Expected results

- [x] Calling without a token returns 401; with a token returns 200.
- [x] Stage throttling Rate 5 / Burst 10 (returns 429 when called in rapid bursts).
