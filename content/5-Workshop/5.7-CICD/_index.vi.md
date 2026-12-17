---
title: "CI/CD"
date: 2026-12-12
weight: 8
chapter: false
pre: " <b> 5.7. </b> "
---


GitHub Actions chạy quét secret (gitleaks), unit test, rồi cập nhật 5 Lambda. Xác thực bằng **OIDC với IAM role**, **không lưu access key** trong GitHub.

> Workshop dựng hạ tầng bằng Console nên pipeline này triển khai **code Lambda** (`update-function-code`). Nếu chuyển hạ tầng sang SAM, thay job deploy bằng `sam validate`, `sam build`, `sam deploy` (dùng cùng role OIDC với quyền CloudFormation tương ứng).

#### 7.0 Chuẩn bị

1. GitHub → **New repository** `sentiment-app` (Private, có README).
2. Kiểm tra / tạo OIDC provider (CloudShell):

```bash
R=ap-southeast-1
aws iam list-open-id-connect-providers --no-cli-pager
# Nếu danh sách chưa có token.actions.githubusercontent.com:
aws iam create-open-id-connect-provider --url https://token.actions.githubusercontent.com \
  --client-id-list sts.amazonaws.com --no-cli-pager
```

3. Tải code 5 hàm về để đưa vào repo:

```bash
mkdir -p ~/sentiment-app/src && cd ~/sentiment-app
for pair in analyze:sentiment-analyze-fn upload_url:sentiment-upload-url-fn batch:sentiment-batch-fn reader:sentiment-reader instant_alert:sentiment-instant-alert; do
  dir=${pair%%:*}; fn=${pair##*:}
  mkdir -p src/$dir
  url=$(aws lambda get-function --region $R --function-name $fn --query 'Code.Location' --output text --no-cli-pager)
  curl -s -o /tmp/$dir.zip "$url" && unzip -o -q /tmp/$dir.zip -d src/$dir
  echo "$fn -> src/$dir: $(ls src/$dir | tr '\n' ' ')"
done
grep -rniE "AKIA|secret|password|token" src/ | head   # đảm bảo không có bí mật trong code
```

![OIDC provider](/images/5-Workshop/step7/s7-01.png)

#### 7.1 IAM role cho GitHub Actions

**Trust policy** chỉ nhận đúng repo và nhánh `main` (tên GitHub phân biệt hoa thường):

```bash
cat > /tmp/trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com"},
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {"token.actions.githubusercontent.com:aud": "sts.amazonaws.com"},
      "StringLike": {"token.actions.githubusercontent.com:sub": "repo:<GITHUB_USER>/sentiment-app:ref:refs/heads/main"}
    }
  }]
}
EOF
aws iam create-role --role-name github-actions-lambda-deploy \
  --assume-role-policy-document file:///tmp/trust.json --max-session-duration 3600 \
  --no-cli-pager --query 'Role.Arn' --output text
```

**Quyền tối thiểu:** chỉ cập nhật code đúng 5 hàm, không đụng DynamoDB, IAM hay API Gateway:

```bash
cat > /tmp/perm.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["lambda:UpdateFunctionCode", "lambda:GetFunction", "lambda:GetFunctionConfiguration"],
    "Resource": [
      "arn:aws:lambda:ap-southeast-1:<ACCOUNT_ID>:function:sentiment-analyze-fn",
      "arn:aws:lambda:ap-southeast-1:<ACCOUNT_ID>:function:sentiment-upload-url-fn",
      "arn:aws:lambda:ap-southeast-1:<ACCOUNT_ID>:function:sentiment-batch-fn",
      "arn:aws:lambda:ap-southeast-1:<ACCOUNT_ID>:function:sentiment-reader",
      "arn:aws:lambda:ap-southeast-1:<ACCOUNT_ID>:function:sentiment-instant-alert"
    ]
  }]
}
EOF
aws iam put-role-policy --role-name github-actions-lambda-deploy \
  --policy-name lambda-code-deploy --policy-document file:///tmp/perm.json --no-cli-pager
```

![IAM role cho GitHub Actions](/images/5-Workshop/step7/s7-02.png)

#### 7.2 – 7.3 Cấu trúc repo, `.gitignore`, unit test

```bash
cd ~/sentiment-app
mkdir -p tests .github/workflows docs && touch docs/troubleshooting-log.md
printf '__pycache__/\n*.pyc\n.pytest_cache/\n*.zip\n*.csv\n*.pem\n.env\ntrust.json\ndash.json\ndocs/screenshots/\n' > .gitignore
```

`tests/test_reader.py` (chỉ kiểm tra xác thực đầu vào, không gọi AWS nên chạy được trên GitHub):

```python
import os, json, importlib.util
os.environ.setdefault("AWS_DEFAULT_REGION", "ap-southeast-1")
os.environ.setdefault("TABLE_NAME", "test-table")
os.environ["ALLOWED_ORIGIN"] = "https://example.cloudfront.net"
ROOT = os.path.join(os.path.dirname(__file__), "..", "src")

def load(name):
    path = os.path.join(ROOT, name, "lambda_function.py")
    spec = importlib.util.spec_from_file_location(f"{name}_fn", path)
    mod = importlib.util.module_from_spec(spec)
    spec.loader.exec_module(mod)
    return mod

app = load("reader")

def call(path, qs=None):
    return app.handler({"path": path, "queryStringParameters": qs}, None)

def test_reviews_needs_a_filter():
    assert call("/reviews")["statusCode"] == 400

def test_reviews_rejects_bad_sentiment():
    assert call("/reviews", {"sentiment": "HAPPY"})["statusCode"] == 400

def test_reviews_rejects_bad_limit():
    assert call("/reviews", {"sentiment": "POSITIVE", "limit": "abc"})["statusCode"] == 400

def test_reviews_rejects_bad_token():
    assert call("/reviews", {"sentiment": "POSITIVE", "next_token": "!!!"})["statusCode"] == 400

def test_trend_rejects_bad_days():
    for d in ("abc", "0", "91"):
        assert call("/stats/trend", {"days": d})["statusCode"] == 400

def test_unknown_path_is_404():
    assert call("/nope")["statusCode"] == 404

def test_error_body_is_json_with_error_key():
    assert "error" in json.loads(call("/reviews")["body"])

def test_cors_header_uses_configured_origin():
    assert app.resp(200, {})["headers"].get("Access-Control-Allow-Origin") == "https://example.cloudfront.net"
```

Chạy `pip install --user -q pytest && python3 -m pytest -q`, kết quả đúng là **8 passed**. Nếu `test_cors_header_uses_configured_origin` fail, code reader trên AWS chưa đọc `ALLOWED_ORIGIN` (xem Bước 5.4): đó là phát hiện thật, hãy sửa code.

![Unit test pass](/images/5-Workshop/step7/s7-03.png)

#### 7.4 Workflow `.github/workflows/deploy.yml`

Hai job: **test** (mọi push/PR: gitleaks + pytest) và **deploy** (chỉ khi push vào `main` và test đã qua: OIDC, zip, cập nhật 5 Lambda).

```yaml
name: test-and-deploy
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
permissions:
  contents: read
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: Quet bi mat (gitleaks)
        uses: gitleaks/gitleaks-action@v2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install pytest boto3
      - name: Chay unit test
        run: python -m pytest -q
  deploy:
    needs: test
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read
    strategy:
      max-parallel: 1
      matrix:
        include:
          - { dir: analyze, fn: sentiment-analyze-fn }
          - { dir: upload_url, fn: sentiment-upload-url-fn }
          - { dir: batch, fn: sentiment-batch-fn }
          - { dir: reader, fn: sentiment-reader }
          - { dir: instant_alert, fn: sentiment-instant-alert }
    steps:
      - uses: actions/checkout@v4
      - name: Dang nhap AWS bang OIDC (khong dung access key)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.AWS_ROLE_ARN }}
          aws-region: ap-southeast-1
      - name: Dong goi
        run: cd src/${{ matrix.dir }} && zip -qr ../../${{ matrix.dir }}.zip .
      - name: Cap nhat Lambda
        run: |
          aws lambda update-function-code --function-name ${{ matrix.fn }} --zip-file fileb://${{ matrix.dir }}.zip --no-cli-pager --query '[FunctionName,LastModified]'
          aws lambda wait function-updated --function-name ${{ matrix.fn }}
      - name: Kiem tra
        run: aws lambda get-function-configuration --function-name ${{ matrix.fn }} --query '[FunctionName,LastModified,LastUpdateStatus]' --no-cli-pager
```

![Workflow file](/images/5-Workshop/step7/s7-04.png)

#### 7.5 Đẩy code, biến `AWS_ROLE_ARN`, chạy pipeline

1. **Tạo biến trước khi push:** Repo → Settings → Secrets and variables → Actions → tab **Variables** → `AWS_ROLE_ARN = arn:aws:iam::<ACCOUNT_ID>:role/github-actions-lambda-deploy`. Đây là biến (ARN không phải bí mật xác thực); tab **Secrets phải trống** (không có access key).
2. Đẩy code (từ máy cá nhân, sau khi tải thư mục về từ CloudShell):

```bash
git clone https://github.com/<GITHUB_USER>/sentiment-app.git
cp -r <THU_MUC_GIAI_NEN>/sentiment-app/. sentiment-app/ && cd sentiment-app
git status      # phải có src/, tests/, .github/, docs/, .gitignore; không có .csv, .zip, ảnh
git add . && git commit -m "Add Lambda code, unit tests and CI/CD pipeline"
git branch -M main && git push -u origin main
```

3. Tab **Actions**: job `test` xanh, rồi 5 job `deploy` xanh. Sửa một dòng (ví dụ thêm comment trong `src/reader/lambda_function.py`) và push lại để thấy `LastModified` mới.
4. **Chứng minh test hỏng thì không deploy:**

```bash
git checkout -b thu-nghiem
sed -i 's/== 404/== 999/' tests/test_reader.py
git commit -am "Intentionally break test" && git push -u origin thu-nghiem
```

Mở pull request vào `main`: job `test` đỏ, job `deploy` bị bỏ qua. Đóng PR, không merge.

![Không có secret/access key](/images/5-Workshop/step7/s7-05.png)
![Pipeline xanh](/images/5-Workshop/step7/s7-06.png)
![Pipeline đỏ khi test hỏng](/images/5-Workshop/step7/s7-07.png)
![Lambda đã cập nhật](/images/5-Workshop/step7/s7-08.png)

#### Kết quả cần có

- [x] Pipeline: gitleaks → pytest → deploy 5 Lambda, chỉ deploy khi push `main`.
- [x] Xác thực OIDC, role quyền tối thiểu, không có access key trong GitHub.
- [x] Có bằng chứng pipeline xanh và pipeline đỏ khi test hỏng.
