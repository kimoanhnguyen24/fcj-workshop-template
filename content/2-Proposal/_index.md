---
title: "Proposal"
date: 2026-12-12
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Customer Review Analysis System for Small E-commerce Shops
## An AWS Serverless Solution for Early Detection of Negative Reviews and Sentiment Trend Tracking

### 1. Executive Summary
The Customer Review Analysis System (*Review Insight Platform*) is designed for small e-commerce shop owners (1–3 operators, from a few dozen to a few hundred orders per day) who sell on marketplaces such as Shopee, TikTok Shop, Lazada, or their own websites. The system automatically collects reviews, classifies sentiment (positive / neutral / negative), extracts the topics customers complain about (product quality, delivery, packaging, customer service, etc.), sends **near real-time alerts** when negative reviews appear, and displays **sentiment trends over time** on a web dashboard.

The platform is built entirely on AWS Serverless services (API Gateway, Lambda, SQS, DynamoDB, Amazon Bedrock, SNS/SES, Cognito, Amplify) with pay-per-use pricing, so operating costs stay at only a few USD per month — suitable for a small shop's budget.

### 2. Problem Statement
*Current Problem*
- Small shop owners usually read reviews manually on each marketplace. As order volume grows, negative reviews are easily missed or discovered too late, hurting the shop rating, conversion rate, and brand reputation.
- Reviews are scattered across multiple sales channels, with no single place to get an overview and compare.
- It is hard to spot trends (for example, a sudden spike in delivery complaints this week) when reading individual reviews in isolation.
- Commercial social listening / customer experience tools are expensive, include many unnecessary features, and mostly handle Vietnamese poorly (slang, abbreviations, missing diacritics, emojis).

*Solution*
The system follows this processing flow:
1. **Review collection**: the shop owner uploads a CSV/Excel file exported from a marketplace, enters reviews manually, or submits reviews through an API/webhook (API Gateway + Lambda). Reviews are placed in an Amazon SQS queue for asynchronous processing, preventing data loss during review spikes.
2. **AI analysis**: AWS Lambda calls Amazon Bedrock (a small, low-cost language model such as Amazon Nova Lite) to classify sentiment, score the degree of negativity, assign topic labels, and summarize the reason for the complaint in Vietnamese. This approach was chosen because Amazon Comprehend does not currently support sentiment analysis for Vietnamese.
3. **Storage**: results are stored in Amazon DynamoDB (fast queries for the dashboard); raw data is stored in Amazon S3 for archiving and later re-analysis.
4. **Early alerts**: when a review's negative score exceeds a threshold (or the number of negative reviews rises abnormally in a short time window), Lambda sends a notification via Amazon SNS/SES (email, extendable to Telegram/Zalo via webhook).
5. **Trend tracking**: EventBridge Scheduler runs daily/weekly aggregation jobs to compute sentiment ratios, highlight top topics, and compare against the previous period.
6. **Dashboard**: a Next.js web application hosted on AWS Amplify, with Amazon Cognito login, showing trend charts, a list of negative reviews to handle, and the ability to mark reviews as responded.

*Benefits and Return on Investment (ROI)*
- Reduces the time to detect negative reviews from days to minutes, so the shop owner can promptly contact customers, issue refunds/exchanges, and limit damage to the shop's reputation.
- Saves time spent reading and summarizing reviews manually (estimated 3–5 hours/week) and provides concrete data to improve products and delivery processes.
- Estimated operating cost is about 1 USD/month (about 12 USD/year) with no hardware cost; retaining just a few customers by handling a negative review in time is enough to offset the cost. Expected payback period is under 3 months.
- The platform can be extended into a multi-shop review analysis tool or integrated with chatbots/automatic reply suggestions in the future.

### 3. Solution Architecture
The system uses an event-driven architecture on AWS Serverless. Reviews enter through API Gateway or S3, are buffered by SQS, processed by Lambda with Amazon Bedrock, stored in DynamoDB, and displayed on a web application secured by Cognito.

<!-- Replace with your own architecture diagram (draw.io or AWS Architecture Icons) -->
![Review Insight Platform Architecture](/images/2-Proposal/platform_architecture.jpeg)

*AWS Services Used*
- *Amazon API Gateway*: API entry point for the web application and the review-ingestion webhook.
- *AWS Lambda*: Handles ingestion, review analysis, trend aggregation, and alert sending (about 4 functions).
- *Amazon SQS*: Queue that buffers reviews, with a Dead-Letter Queue for reviews that fail processing.
- *Amazon Bedrock*: Classifies sentiment, assigns topics, and summarizes complaint reasons in Vietnamese.
- *Amazon DynamoDB*: Stores analyzed reviews and daily/weekly aggregated metrics.
- *Amazon S3*: Stores uploaded raw review files and a data copy for re-analysis.
- *Amazon SNS / SES*: Sends negative review alerts by email.
- *Amazon EventBridge Scheduler*: Triggers periodic aggregation jobs.
- *AWS Amplify*: Hosts the Next.js web interface.
- *Amazon Cognito*: Manages login and authorization for shop owners/staff.
- *Amazon CloudWatch*: Monitors logs, metrics, and budget/error alarms.

*Component Design*
- *Data collection*: CSV/Excel upload, manual entry, or API calls; normalized into a common format (order ID, product, star rating, content, time, sales channel).
- *Preprocessing*: Text cleaning, duplicate review removal, and using the star rating as an additional signal for the model.
- *AI analysis*: A structured prompt requires the model to return JSON (sentiment, negative score, topics, summary); multiple reviews are batched into a single call to reduce cost.
- *Alerting*: Threshold rules (for example 1–2 star reviews or a negative score ≥ 0.8) and spike detection (for example ≥ 3 negative reviews for the same product within 24 hours).
- *Storage & querying*: DynamoDB with keys by shop/product/time and a secondary index by sentiment for fast retrieval of negative reviews.
- *Web interface*: Dashboard (sentiment ratio by day/week, top complaint topics, reviews to handle) and an alert threshold configuration page.
- *User management*: Cognito with *shop owner* and *staff* user groups.

### 4. Technical Implementation
*Implementation Phases*
The project is divided into 4 phases covering 12 steps (Step 0–11):

**Phase 1 – Preparation and Foundation (Step 0)**
- Install tools: Python 3.12, Git, AWS CLI v2, SAM CLI.
- Account security: enable MFA for the root user, work with an IAM user or IAM Identity Center. Select the `ap-southeast-1` Region and verify that Amazon Comprehend is available.
- Cost control: create an AWS Budget of 10 USD/month with alerts at 50% and 80%.
- Write a short problem statement and **measurable success criteria**:
    - `/analyze` responds in under 2 seconds.
    - Process a CSV file of 1,000 reviews in under 1 minute.
    - Send an alert email when the negative review ratio exceeds a threshold.
    - Operating cost under X USD/month (X is fixed after the cost estimation in Step 9).
- Create the repository, `.gitignore`, `docs/troubleshooting-log.md` (an error log used for the Troubleshooting & Reflection section), and enable secret scanning with gitleaks.

**Phase 2 – Backend and API Development (Step 1–4)**
- *Step 1 – Core backend*:
    - DynamoDB with primary key `id` and attributes `product_id`, `sentiment`, `scores`, `created_at`, `expires_at` (TTL enabled).
    - Two GSIs: `product_id` + `created_at` (view by product) and `sentiment` + `created_at` (quickly fetch negative reviews).
    - An `analyze` Lambda calls `DetectSentiment`, writes to DynamoDB, and emits structured JSON logs.
    - Verify with `curl`, inspect data in DynamoDB and logs in CloudWatch.
- *Step 2 – Authentication and abuse protection*:
    - Cognito User Pool, App Client, and a Cognito Authorizer for API Gateway.
    - Usage plan/stage throttling to prevent abuse and avoid unexpected Comprehend costs.
    - Test: calling without a token returns 401, with a token returns 200.
- *Step 3 – Batch pipeline for CSV processing*:
    - A `/upload-url` API returns a presigned URL to upload CSV files to S3 (Block Public Access and SSE encryption enabled).
    - S3 Events are sent to SQS, with a Dead-Letter Queue (`maxReceiveCount` = 3).
    - A `batch` Lambda reads the CSV, validates each row, calls `BatchDetectSentiment` (up to 25 texts per call), and writes to DynamoDB using batch write.
    - **Idempotent** processing (re-running does not create duplicate records), skipping invalid rows and logging them.
    - Test: valid CSV, CSV with missing columns, empty text, text exceeding 5,000 bytes.
- *Step 4 – Data read API*:
    - `GET /reviews?sentiment=NEGATIVE&product_id=...`
    - `GET /stats/products`: review count and sentiment ratio per product.
    - `GET /stats/trend?days=30`: daily sentiment trend.
    - Statistics are aggregated through GSI queries; at this scale neither Athena nor QuickSight is needed.

**Phase 3 – Frontend, Monitoring, and CI/CD (Step 5–7)**
- *Step 5 – Frontend*:
    - A static website (plain HTML/JS or React) with: login, review entry form, CSV upload, negative review table, and per-product and trend charts (Chart.js).
    - Hosted on private S3 and served through CloudFront with Origin Access Control (OAC).
    - Change the API CORS setting from `*` to the CloudFront domain.
- *Step 6 – Monitoring and alerting (the highlight of the project)*:
    - Custom metrics via CloudWatch EMF: `ReviewsAnalyzed`, `NegativeReviews`, `AnalyzeLatency`.
    - Alarms: Lambda errors/throttles; API Gateway 5xx and latency; messages in the DLQ (`ApproximateNumberOfMessagesVisible` > 0); negative review ratio above a threshold (metric math = `NegativeReviews` / `ReviewsAnalyzed`); cost above a threshold (AWS Budget).
    - All alarms are sent to SNS email; add a consolidated CloudWatch Dashboard.
    - Set log retention to 7–14 days and enable CloudTrail.
    - Extension: instant alerts for individual highly negative reviews (Negative score > 0.9) so the shop owner can respond early.
- *Step 7 – CI/CD (individual contribution)*:
    - GitHub Actions runs `sam validate`, unit tests, `sam build`, and `sam deploy`.
    - Authenticate with OIDC to an IAM role; no access keys are stored in GitHub.

**Phase 4 – Testing, Cost Estimation, Demo, and Clean-up (Step 8–11)**
- *Step 8 – Testing and measurement*:
    - Functional: clear Positive, Negative, Neutral, and Mixed sentences.
    - Error scenarios: invalid JSON, empty text, text over 5,000 bytes, no token, rapid repeated calls to trigger throttling, malformed CSV (goes to the DLQ).
    - Light load test with k6 or Artillery, recording latency and error rate.
    - Preliminary accuracy: use a sample CSV with a label column that the team assigns manually, compare it against Comprehend results, and state clearly that this is only a preliminary evaluation.
    - Trigger a real alarm by uploading a burst of negative reviews; capture screenshots of the alarm switching to `ALARM` and the received email.
- *Step 9 – Cost estimation*:
    - Load scenario: 10,000 reviews/month, an average of 300 characters per review.
    - Enter into the AWS Pricing Calculator: Comprehend, Lambda, API Gateway, DynamoDB, S3, CloudFront, Cognito, CloudWatch, SNS, SQS; export a link or PDF.
    - Optimization section: use batch APIs, Lambda on ARM (Graviton), DynamoDB on-demand + TTL, S3 lifecycle, log retention, leverage the Free Tier and Budgets.
- *Step 10 – Demo and report*:
    - Record a 3–5 minute video: login, entering a review, CSV upload, dashboard, CloudWatch, alarm and email, error testing.
    - Keep the CloudFront link live until grading is finished.
    - Finalize the architecture diagram (draw.io), the Troubleshooting & Reflection section from the error log, and translate the report into bilingual form.
- *Step 11 – Clean-up*:
    - Empty the S3 buckets (web, upload, export, log) and then run `sam delete`.
    - Manually check for leftover resources: CloudFront, Cognito, DynamoDB, log groups, SNS subscriptions, alarms, KMS key (if any), OIDC IAM role, Budget.
    - Review Cost Explorer after 24–48 hours to make sure no further charges are incurred.

*Technical Requirements*
- *Languages and tools*: Python 3.12 for Lambda (ARM architecture), AWS SAM for infrastructure as code, Git/GitHub, GitHub Actions, gitleaks, AWS CLI v2.
- *AWS services*: Amazon Comprehend (`DetectSentiment`, `BatchDetectSentiment`), API Gateway, Lambda, DynamoDB (on-demand, TTL, 2 GSIs), S3, SQS + DLQ, Cognito, CloudFront (OAC), CloudWatch (EMF, Alarms, Dashboard, Logs), SNS, CloudTrail, AWS Budgets.
- *Comprehend limits to respect*: each text is limited to 5,000 bytes; `BatchDetectSentiment` accepts up to 25 texts per call; the supported input language must be confirmed (see the Risk section).
- *Security*: least-privilege IAM roles, S3 Block Public Access and SSE, HTTPS, no access keys stored in the repo/GitHub (gitleaks + OIDC), CORS restricted to the CloudFront domain.
- *Frontend*: plain HTML/JS or React, Chart.js, login through Cognito.
- *Testing*: unit tests, functional and error-scenario testing, load testing with k6/Artillery.

### 5. Roadmap & Implementation Milestones
- *Before the internship (Month 0)*: Survey the needs of small shop owners, collect a sample review set, and identify common complaint topics.
- *Internship (Month 1–3)*:
    - Month 1: Learn the required AWS services, design the architecture, experiment with sentiment analysis prompts, and estimate costs.
    - Month 2: Build the ingestion, analysis, storage, and alerting flow; adjust the architecture to optimize cost.
    - Month 3: Complete the trend dashboard, test with real data, deploy, and write the documentation/workshop.
- *After deployment*: Collect feedback from shop owners, improve model accuracy, and research direct integration with marketplace APIs.

### 6. Budget Estimation
> The figures below are initial estimates assuming about **3,000 reviews/month**, about 100 tokens per review, running in a single AWS Region; they will be refined with the [AWS Pricing Calculator](https://calculator.aws/) in phase 2.

*Infrastructure costs (estimated per month)*
- AWS Lambda: 0.00 USD (within the free tier, about 20,000 invocations).
- Amazon API Gateway: 0.01 USD (about 5,000 requests).
- Amazon SQS: 0.00 USD (under 1 million requests).
- Amazon Bedrock (Amazon Nova Lite, batched reviews): 0.15 USD (about 1.2 million input tokens, 0.2 million output tokens).
- Amazon DynamoDB (on-demand): 0.10 USD.
- Amazon S3: 0.05 USD (under 2 GB).
- Amazon SNS / SES: 0.01 USD (alert emails).
- Amazon EventBridge Scheduler: 0.00 USD.
- AWS Amplify (hosting & build): 0.35 USD.
- Amazon Cognito: 0.00 USD (under 10,000 MAU).
- Amazon CloudWatch (logs & budget alarms): 0.30 USD.

*Total*: about 1.0 USD/month, about 12 USD/12 months.
- *Hardware*: 0 USD (no dedicated devices required).

### 7. Risk Assessment
*Risk Matrix*
- The model misclassifies sentiment (slang, sarcasm, missing diacritics): High impact, medium probability.
- Difficulty obtaining review data automatically from marketplaces (restricted APIs): Medium impact, high probability.
- Budget overrun due to growth in review volume or model calls: Medium impact, low probability.
- Exposure of customers' personal information in review content: High impact, low probability.
- Too many alerts (false positives) causing alert fatigue for the shop owner: Medium impact, medium probability.

*Mitigation Strategies*
- Model quality: Combine the star rating with the model output, evaluate on a manually labeled dataset, and let the shop owner correct labels and use this feedback to improve prompts.
- Data source: Support CSV/Excel upload and a generic API as the primary approach; direct marketplace API integration is an extension.
- Cost: Set AWS Budgets and alerts, limit the number of Bedrock calls per day, and batch reviews when calling the model.
- Privacy: Mask personal information before sending to the model, encrypt data, and apply least-privilege IAM.
- Alerts: Allow customizable thresholds and group alerts into time-window digests.

*Contingency Plan*
- If Bedrock is unavailable or the quota is exceeded: reviews are kept in SQS/DLQ and reprocessed later; sentiment can temporarily be derived from star ratings.
- Use AWS CDK/CloudFormation to quickly rebuild the entire infrastructure when needed.
- If costs get out of control: pause automatic analysis and switch to scheduled batch analysis.

### 8. Expected Outcomes
*Technical improvements*: Shop owners receive negative review alerts within minutes instead of discovering them manually after hours or days; a centralized dashboard tracks sentiment trends and prominent complaint topics. The target sentiment classification accuracy is 85% or higher on a Vietnamese test set.
*Long-term value*: A labeled review dataset serves as a foundation for product improvement and customer care and can be reused for future AI research; the serverless architecture scales easily to multiple shops and sales channels at low cost.
