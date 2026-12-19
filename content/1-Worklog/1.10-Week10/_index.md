---
title: "Week 10 Worklog"
date: 2026-11-30
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Prepare the environment and secure the account for the **Customer Review Analysis System** project (Python 3.12, Git, AWS CLI v2, SAM CLI, MFA, AWS Budgets).
* Define the problem statement and measurable success criteria, and verify that Amazon Comprehend is usable (Region, supported languages).
* Build the core backend: DynamoDB (2 GSIs, TTL) and an `analyze` Lambda that calls `DetectSentiment` and writes structured JSON logs.
* Add Amazon Cognito authentication to API Gateway and throttling to prevent abuse.

### Tasks to be carried out this week:
| Day | Task | Start Date | End Date | Reference Material |
| --- | ---- | ---------- | -------- | ------------------ |
| 2 | - **Step 0: Preparation** <br>&emsp; + Install Python 3.12, Git, AWS CLI v2, SAM CLI <br>&emsp; + Enable MFA for root, work with an IAM user/Identity Center <br>&emsp; + Select Region `ap-southeast-1`, verify Amazon Comprehend is available <br>&emsp; + Create an AWS Budget of 10 USD/month with alerts at 50% and 80% <br> - Write the problem statement and measurable success criteria <br>&emsp; + `/analyze` responds in under 2 seconds <br>&emsp; + Process a 1,000-review CSV in under 1 minute <br>&emsp; + Alert email when the negative review ratio exceeds a threshold <br>&emsp; + Operating cost under X USD/month | 30/11/2026 | 30/11/2026 | <https://docs.aws.amazon.com/comprehend/latest/dg/what-is.html> |
| 3 | - Learn the limits of Amazon Comprehend <br>&emsp; + Languages supported for sentiment analysis, then choose how to handle Vietnamese data (translate first with Amazon Translate or use English data) <br>&emsp; + Each text is limited to 5,000 bytes, `BatchDetectSentiment` accepts up to 25 texts per call <br> - **Practice:** Create the repository, `.gitignore`, `docs/troubleshooting-log.md` and enable secret scanning with gitleaks <br> - Try `DetectSentiment` from the AWS CLI with a few sample sentences | 01/12/2026 | 01/12/2026 | <https://docs.aws.amazon.com/comprehend/latest/dg/supported-languages.html> |
| 4 | - **Step 1: Core backend (1/2)** <br>&emsp; + Create the AWS SAM template for the DynamoDB table: primary key `id`, attributes `product_id`, `sentiment`, `scores`, `created_at`, `expires_at` (TTL enabled) <br>&emsp; + Add two GSIs: `product_id` + `created_at` (view by product) and `sentiment` + `created_at` (quickly fetch negative reviews) | 02/12/2026 | 02/12/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html> |
| 5 | - **Step 1: Core backend (2/2)** <br>&emsp; + Write the `analyze` Lambda (Python 3.12, ARM): validate input, call `DetectSentiment`, write to DynamoDB, emit structured JSON logs <br>&emsp; + Create the `POST /analyze` endpoint on API Gateway <br>&emsp; + Verify with `curl`, inspect data in DynamoDB and logs in CloudWatch <br>&emsp; + Record encountered errors in `docs/troubleshooting-log.md` | 03/12/2026 | 03/12/2026 | <https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html> |
| 6 | - **Step 2: Cognito + throttling** <br>&emsp; + Create a Cognito User Pool, App Client and Cognito Authorizer for API Gateway <br>&emsp; + Configure a usage plan/stage throttling to prevent abuse and avoid unexpected Comprehend costs <br> - **Practice:** Test that calling without a token returns 401 and with a token returns 200 <br> - Weekly wrap-up, update the error log | 04/12/2026 | 04/12/2026 | <https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html> |


### Week 10 Achievements:

* Completed environment preparation and account security (MFA, IAM user/Identity Center, AWS Budgets with 50% and 80% alerts).
* Clearly defined the problem, the measurable success criteria, and the limits of Amazon Comprehend (language, 5,000 bytes, 25 texts per call).
* Built the core backend with AWS SAM:
  * DynamoDB with TTL and 2 GSIs (by product, by sentiment)
  * `analyze` Lambda calling `DetectSentiment`, storing results and emitting structured JSON logs
* Protected the API with a Cognito Authorizer and throttling; tested the 401 (no token) and 200 (with token) scenarios.
* Set up the repository with gitleaks and started the error log for the Troubleshooting & Reflection section.
