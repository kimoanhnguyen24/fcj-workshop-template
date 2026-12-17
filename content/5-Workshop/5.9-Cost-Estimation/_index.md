---
title: "Cost Estimation"
date: 2026-12-12
weight: 10
chapter: false
pre: " <b> 5.9. </b> "
---


#### 9.1 Load scenario

- **10,000 reviews/month**, each averaging **300 characters**, in English, analyzed with Comprehend Sentiment.
- ~70% via `/analyze` API, ~30% via CSV upload (still 10,000 total); ~500 `/upload-url` requests/month; under 100 MAU.
- Each Lambda invocation ~100 ms, 512 MB (k6 measured an average of 64 ms under normal load). Singapore region.

Derived quantities:

| Service | Quantity |
|---------|----------|
| Comprehend | 1 unit = 100 characters, minimum 3 units/request → 10,000 × 3 = **30,000 units/month** |
| Lambda | ~11,000 invocations, ~550 GB-seconds |
| API Gateway | ~10,500 requests |
| DynamoDB | 10,000 writes (item < 1 KB), ~20,000 reads |
| CloudWatch Logs | ~20 MB/month |

Scaling scenarios for comparison: 100,000 and 1,000,000 reviews/month.

#### 9.2 Enter into AWS Pricing Calculator

Go to [calculator.aws](https://calculator.aws) → **Create estimate**, and add each service in the **Asia Pacific (Singapore)** region:

| Service | How to enter |
|---------|--------------|
| Amazon Comprehend | Sentiment analysis (NLP), 30,000 units/month |
| AWS Lambda | x86 (then compare with ARM), 11,000 requests, 100 ms, 512 MB |
| Amazon API Gateway | REST API, 10,500 requests, no caching |
| Amazon DynamoDB | On-demand, Standard, 1 GB, 10,000 writes + 20,000 reads (eventually consistent) |
| Amazon S3 | Standard, 1 GB, 500 PUT, 2,000 GET |
| Amazon CloudFront | 1 GB data transfer out to internet, 10,000 HTTPS requests |
| Amazon Cognito | User pool, 100 MAU, Essentials (or Lite) tier |
| Amazon CloudWatch | 3 custom metrics, actual alarm count, 1 dashboard, 0.02 GB logs |
| Amazon SNS | Email, ~500 notifications |
| Amazon SQS | Standard, ~1,000 requests (including DLQ) |

**Expected results for cross-checking** (the figures in the Calculator are official; verify Singapore pricing for DynamoDB, S3, CloudFront, SNS, and SQS):

| Service | Full monthly price |
|---------|--------------------|
| Comprehend | ≈ 3.00 USD |
| Lambda | ≈ 0.01 USD |
| API Gateway | ≈ 0.04 USD |
| DynamoDB | ≈ 0.03 USD |
| S3 | ≈ 0.05 USD |
| CloudFront, Cognito, SNS, SQS | ≈ 0 |
| CloudWatch | ≈ 0–1.3 USD |
| **Total** | **≈ 4–5 USD** (near 0 during the first 12 months thanks to Free Tier) |

**Sensitivity by scale** (rough estimate):

| Reviews/month | Comprehend | Estimated total |
|---------------|------------|-----------------|
| 10,000 | 3 USD | ≈ 4–5 USD |
| 100,000 | 30 USD | ≈ 35–40 USD |
| 1,000,000 | 300 USD | ≈ 310–330 USD |

Comprehend accounts for nearly the entire cost at every scale, while all other services are almost negligible.

**Export link/PDF:** My Estimate → **Share** → Agree and continue → copy public link; **Export** → PDF (or CSV). In the report, paste the link, attach the PDF, and screenshot the summary table. The Calculator link is public to anyone with the URL, so do not enter sensitive information in the description.

![Add services to estimate](/images/5-Workshop/step9/s9-01.png)
![Configure Comprehend](/images/5-Workshop/step9/s9-02.png)
![Configure other services](/images/5-Workshop/step9/s9-03.png)
![Configure CloudWatch, SNS, SQS](/images/5-Workshop/step9/s9-04.png)
![My Estimate summary table](/images/5-Workshop/step9/s9-05.png)
![Export PDF / share link](/images/5-Workshop/step9/s9-06.png)

#### 9.3 Cost optimization

| # | Measure | Implementation | Impact |
|---|---------|----------------|--------|
| 1 | **Batch API** | `BatchDetectSentiment` (up to 25 texts/call) for the CSV flow | Reduces invocations and Lambda duration, avoids throttling. Does not lower Comprehend pricing (minimum 3 units per text still applies) |
| 2 | **Lambda ARM (Graviton2)** | Use `arm64`, verify library compatibility | ~20% lower GB-second rate than x86; at this scale saves only a few cents |
| 3 | **DynamoDB on-demand + TTL** | Keep on-demand (low, uneven traffic), enable TTL `expires_at` | Avoids paying for unused capacity; TTL deletes are free |
| 4 | **S3 lifecycle** | Delete `uploads/` objects after 7–30 days, abort incomplete multipart uploads after 7 days | Prevents storage from growing indefinitely |
| 5 | **Log retention** | 7–14 day retention on all log groups; minimize DEBUG logs | Ingestion is the expensive part of CloudWatch Logs (0.50 USD/GB) |
| 6 | **Leverage Free Tier** | Comprehend 50,000 units/month (12 months), Lambda 1M requests, API Gateway 1M requests (12 months), Cognito 10,000 MAU, CloudWatch 10 metrics/10 alarms/5 GB logs | The 10,000-review scenario fits well within Free Tier. Comprehend and API Gateway free tiers expire after 12 months |
| 7 | **AWS Budgets** | Cost budget 10 USD/month, alerts at 50%, 80% (actual), 100% (forecasted) | Early detection of unexpected spend |
| 8 | **Reduce redundant calls** | Deduplicate reviews before calling Comprehend; keep the 5,000-byte limit | Reduces billable Comprehend units |
| 9 | **Scaling option: HTTP API** | Switch REST API to HTTP API (~1 USD vs 3.50 USD/million requests) | Only worthwhile at high volume; requires re-checking throttling and authorizer |

**Suggested conclusion:** estimated operating cost is about **4–5 USD/month** at 10,000 reviews (under the 10 USD threshold), driven mainly by Comprehend. The most impactful measures are controlling the text volume sent to Comprehend, setting log retention, and configuring Budgets; ARM, batching, and TTL are minor improvements that pay off as the system grows.

#### Resource cleanup (when finishing the lab)

To avoid ongoing charges: delete the CloudFront distribution (disable first), S3 buckets (`sentiment-uploads-*`, `sentiment-frontend-*`, `sentiment-cloudtrail-*`), API Gateway `sentiment-api`, all `sentiment-*` Lambdas, SQS (`sentiment-batch-queue`, `sentiment-batch-dlq`), DynamoDB table `sentiment-results`, Cognito User Pool, SNS topic, CloudWatch alarms/dashboard (`sentiment-*`), CloudTrail `sentiment-trail`, and IAM roles `sentiment-*` and `github-actions-lambda-deploy`. Keep the Budget.

#### Expected deliverables

- [x] Pricing Calculator link/PDF with all 10 services.
- [x] Cost optimization table and conclusion compared against the < 10 USD/month target.
