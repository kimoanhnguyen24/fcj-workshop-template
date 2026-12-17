---
title: "CI/CD"
date: 2026-12-12
weight: 8
chapter: false
pre: " <b> 5.7. </b> "
---


GitHub Actions runs secret scanning (gitleaks), unit tests, and then updates the 5 Lambdas. Authentication uses **OIDC with an IAM role**, with **no access keys stored** in GitHub.

> The workshop builds infrastructure via the Console, so this pipeline deploys **Lambda code** (`update-function-code`). If migrating infrastructure to SAM, replace the deploy job with `sam validate`, `sam build`, and `sam deploy` (using the same OIDC role with the corresponding CloudFormation permissions).

#### 7.0 Preparation

1. GitHub → **New repository** `sentiment-app` (Private, with README).
2. Check / create the OIDC provider (CloudShell):

```bash
R=ap-southeast-1
aws iam list-open-id-connect-providers --no-cli-pager
# If the list does not yet contain token.actions.githubusercontent.com:
aws iam create-open-id-connect-provider --url https://token.actions.githubusercontent.com \
  --client-id-list sts.amazonaws.com --no-cli-pager
```

3. Download the code for the 5 functions to put into the repo:

```bash
mkdir -p ~/sentiment-app/src && cd ~/sentiment-app
for pair in analyze:sentiment-analyze-fn upload_url:sentiment-upload-url-fn batch:sentiment-batch-fn reader:sentiment-reader instant_alert:sentiment-instant-alert; do
  dir=${pair%%:*}; fn=${pair##*:}
  mkdir -p src/$dir
  url=$(aws lambda get-function --region $R --function-name $fn --query 'Code.Location' --output text --no-cli-pager)
  curl -s -o /tmp/$dir.zip "$url" && unzip -o -q /tmp/$dir.zip -d src/$dir
  echo "$fn -> src/$dir: $(ls src/$dir | tr '\n' ' ')"
done
grep -rniE "AKIA|secret|password|token" src/ | head   # ensure there are no secrets in the code
```

![OIDC provider](/images/5-Workshop/step7/s7-01.png)

#### 7.1 IAM role for GitHub Actions

The **trust policy** only accepts the exact repo and `main` branch (GitHub names are case-sensitive):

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

**Least-privilege permissions:** only update code for the exact 5 functions, without touching DynamoDB, IAM, or API Gateway:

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

![IAM role for GitHub Actions](/images/5-Workshop/step7/s7-02.png)

#### 7.2 – 7.3 Repo structure, `.gitignore`, unit tests

```bash
cd ~/sentiment-app
mkdir -p tests .github/workflows docs && touch docs/troubleshooting-log.md
printf '__pycache__/\n*.pyc\n.pytest_cache/\n*.zip\n*.csv\n*.pem\n.env\ntrust.json\ndash.json\ndocs/screenshots/\n' > .gitignore
```

`tests/test_reader.py` (only tests input validation, does not call AWS so it can run on GitHub):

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

Run `pip install --user -q pytest && python3 -m pytest -q`; the expected result is **8 passed**. If `test_cors_header_uses_configured_origin` fails, the reader code on AWS does not yet read `ALLOWED_ORIGIN` (see Step 5.4): that is a real finding, so fix the code.

![Unit tests passing](/images/5-Workshop/step7/s7-03.png)

#### 7.4 Workflow `.github/workflows/deploy.yml`

Two jobs: **test** (every push/PR: gitleaks + pytest) and **deploy** (only on push to `main` after tests pass: OIDC, zip, update 5 Lambdas).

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

#### 7.5 Push code, `AWS_ROLE_ARN` variable, run pipeline

1. **Create the variable before pushing:** Repo → Settings → Secrets and variables → Actions → **Variables** tab → `AWS_ROLE_ARN = arn:aws:iam::<ACCOUNT_ID>:role/github-actions-lambda-deploy`. This is a variable (an ARN is not an authentication secret); the **Secrets tab must remain empty** (no access keys).
2. Push code (from your local machine, after downloading the folder from CloudShell):

```bash
git clone https://github.com/<GITHUB_USER>/sentiment-app.git
cp -r <THU_MUC_GIAI_NEN>/sentiment-app/. sentiment-app/ && cd sentiment-app
git status      # must contain src/, tests/, .github/, docs/, .gitignore; no .csv, .zip, or images
git add . && git commit -m "Add Lambda code, unit tests and CI/CD pipeline"
git branch -M main && git push -u origin main
```

3. **Actions** tab: the `test` job turns green, then the 5 `deploy` jobs turn green. Edit a line (for example, add a comment in `src/reader/lambda_function.py`) and push again to see the new `LastModified`.
4. **Prove that failing tests block deployment:**

```bash
git checkout -b thu-nghiem
sed -i 's/== 404/== 999/' tests/test_reader.py
git commit -am "Intentionally break test" && git push -u origin thu-nghiem
```

Open a pull request into `main`: the `test` job turns red, and the `deploy` job is skipped. Close the PR without merging.

![No secrets/access keys](/images/5-Workshop/step7/s7-05.png)
![Green pipeline](/images/5-Workshop/step7/s7-06.png)
![Red pipeline when tests fail](/images/5-Workshop/step7/s7-07.png)
![Updated Lambda](/images/5-Workshop/step7/s7-08.png)

#### Expected deliverables

- [x] Pipeline: gitleaks → pytest → deploy 5 Lambdas, only deploying on push to `main`.
- [x] OIDC authentication, least-privilege role, no access keys in GitHub.
- [x] Evidence of both a green pipeline and a red pipeline when tests fail.
