---
title: "Preparation"
date: 2026-12-12
weight: 1
chapter: false
pre: " <b> 5.0. </b> "
---


**Goal:** set up a secure working environment, keep costs under control, and define measurable success criteria before writing code.

#### 0.1 Install Tools

Install **Python 3.12**, **Git**, **AWS CLI v2**, and **SAM CLI**. Verify:

```bash
python --version
git --version
aws --version
sam --version
```

> Most of the workshop is done in the AWS Console and CloudShell, so your local machine only needs Git, PowerShell (or curl), and k6 in Step 8.

#### 0.2 Secure Your AWS Account

**0.2.1 Enable MFA for the root user**

1. Sign in as the root user → top-right corner, select your account name → **Security credentials**.
2. **Multi-factor authentication (MFA)** → **Assign MFA device** → choose Authenticator app, scan the QR code, and enter 2 consecutive codes.

![Enable MFA for root](/images/5-Workshop/step0/s0-01.png)

**0.2.2 Create a daily working account (IAM Identity Center or IAM user)**

Do not use the root user for daily work. Create a user in **IAM Identity Center** (recommended) and assign administrator permissions for the lab, then sign in via your AWS access portal.

![Create Identity Center user](/images/5-Workshop/step0/s0-02.png)
![Sign in via access portal](/images/5-Workshop/step0/s0-03.png)

#### 0.3 Select Region and Verify Comprehend

1. Select the **Asia Pacific (Singapore) ap-southeast-1** region in the top-right corner of the Console.
2. Open **Amazon Comprehend** and test **Real-time analysis** with an English sentence to make sure the service is available.

![Select region](/images/5-Workshop/step0/s0-04.png)
![Comprehend in ap-southeast-1](/images/5-Workshop/step0/s0-05.png)
![Test sentiment analysis](/images/5-Workshop/step0/s0-06.png)

**Vietnamese limitation:** Comprehend Sentiment does not support Vietnamese, so the sample data in this workshop is in English. Document this limitation clearly in your report.

![List of supported languages](/images/5-Workshop/step0/s0-07.png)

#### 0.4 Create an AWS Budget

1. **Billing and Cost Management** → **Budgets** → **Create budget** → **Cost budget**.
2. Amount: **10 USD/month**; add alerts at **50%** and **80%** (Actual), optionally 100% (Forecasted), delivered by email.

![Create 10 USD Budget](/images/5-Workshop/step0/s0-08.png)

#### 0.5 Problem Statement and Success Criteria

**Problem statement.** Small shop owners read reviews manually, making it easy to miss negative reviews and hard to spot trends. The system automatically analyzes sentiment, sends early alerts, and visualizes trends at low cost.

**Success criteria:**

- `/analyze` responds in under **2 seconds** (p95).
- Processes a **1,000-review CSV in under 1 minute**.
- Sends an **email alert** when the negative review rate exceeds the threshold.
- Operating cost under **10 USD/month** (estimated 4–5 USD).

#### 0.6 Repo, `.gitignore`, Troubleshooting Log, Secret Scanning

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

`docs/troubleshooting-log.md` records each issue following the template: **Symptom → Root Cause → How Detected → Resolution**.

Scan for secrets with **gitleaks** (runs in GitHub Actions in [Step 7](../5.7-cicd/), and can be run locally):

```bash
gitleaks detect --source . -v
```

#### Expected Outcomes

- [x] Root MFA enabled, signed in with a regular user.
- [x] Region ap-southeast-1 selected, Comprehend working.
- [x] 10 USD Budget with 50% / 80% alerts.
- [x] Repo has `.gitignore`, `docs/troubleshooting-log.md`, and gitleaks.
