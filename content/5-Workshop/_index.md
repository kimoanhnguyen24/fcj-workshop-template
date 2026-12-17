---
title: "Workshop"
date: 2026-12-12
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Workshop: Customer Review Sentiment Analysis System (AWS Serverless)

#### Overview

This workshop guides you step by step through building a **customer review analysis system for a small e-commerce shop**: ingesting reviews (individual reviews or CSV files), analyzing sentiment with **Amazon Comprehend**, storing results in **DynamoDB**, displaying them on the web, and **sending email alerts** when negative reviews surge. Everything runs serverless, with an estimated cost of around 4–5 USD/month at 10,000 reviews.

> [!NOTE]
> The workshop uses Comprehend with **English** (`LanguageCode="en"`) because Comprehend does not yet support Vietnamese sentiment analysis. A Bedrock approach for Vietnamese is outlined in the [Proposal](../2-proposal/) section as a future extension.

#### Overall Architecture

![Overall Architecture](/images/5-Workshop/Architecture.png)

#### Success Criteria (Measurable)

| # | Criterion | Measured in |
|---|-----------|-------------|
| 1 | `/analyze` responds in under 2 seconds (p95) | [Step 8](5.8-testing/) (k6) |
| 2 | Processes a 1,000-review CSV in under 1 minute | [Step 3](5.3-batch-pipeline/), [Step 8](5.8-testing/) |
| 3 | Sends an email alert when the negative review rate exceeds the threshold | [Step 6](5.6-monitoring-alerting/), [Step 8](5.8-testing/) |
| 4 | Operating cost under 10 USD/month | [Step 9](5.9-cost-estimation/) |

#### Implementation Steps

| Step | Content |
|------|---------|
| [Step 0](5.0-preparation/) | Preparation: account security, region, Budget, repo, gitleaks |
| [Step 1](5.1-core-backend/) | Core backend: DynamoDB + 2 GSIs, Lambda `analyze`, API Gateway |
| [Step 2](5.2-cognito-throttling/) | Cognito, Authorizer, throttling |
| [Step 3](5.3-batch-pipeline/) | Batch pipeline: presigned URL, S3 → SQS (+DLQ) → Lambda batch |
| [Step 4](5.4-read-api/) | Read API: `/reviews`, `/stats/products`, `/stats/trend` |
| [Step 5](5.5-frontend/) | Frontend: private S3 + CloudFront (OAC), Chart.js, CORS |
| [Step 6](5.6-monitoring-alerting/) | Monitoring & alerting: EMF, Alarm, Dashboard, CloudTrail, instant alerts |
| [Step 7](5.7-cicd/) | CI/CD: GitHub Actions + OIDC |
| [Step 8](5.8-testing/) | Testing & measurement: functional, error, k6, accuracy, real alarm trigger |
| [Step 9](5.9-cost-estimation/) | Cost estimation & optimization |

#### Conventions

- Region: **ap-southeast-1 (Singapore)**. All resource names use the prefix `sentiment-`.
- `<ACCOUNT_ID>` is your 12-digit AWS account ID; `<API_ID>`, `<CLOUDFRONT_DOMAIN>`, etc. are the values you record when creating resources.
- Do not include **passwords, tokens, access keys, Account IDs, or real email addresses** in the repo or screenshots. Mask sensitive information before adding images to your report.
