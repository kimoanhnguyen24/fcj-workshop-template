---
title: "Week 11 Worklog"
date: 2026-12-07
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Support Vietnamese reviews in the **Customer Review Analysis System**: detect the language and translate to English with Amazon Translate before sentiment analysis.
* Write unit tests for the `analyze` Lambda and test locally with the AWS SAM CLI.
* Build email alerts for when the negative review ratio exceeds a threshold (EventBridge Scheduler, `alert` Lambda, Amazon SNS).
* Set up monitoring with CloudWatch Alarms, a CloudWatch Dashboard and AWS X-Ray, and re-measure the success criteria.

### Tasks to be carried out this week:
| Day | Task | Start Date | End Date | Reference Material |
| --- | ---- | ---------- | -------- | ------------------ |
| 2 | - **Vietnamese review support** <br>&emsp; + Call `DetectDominantLanguage` to detect the review language <br>&emsp; + If it is not English, call Amazon Translate `TranslateText` to translate it to English before calling `DetectSentiment` <br>&emsp; + Store the original text, the translated text and the language code in DynamoDB <br>&emsp; + Update the Lambda IAM policy following least privilege (add only `translate:TranslateText` and `comprehend:DetectDominantLanguage`) | 07/12/2026 | 07/12/2026 | <https://docs.aws.amazon.com/translate/latest/dg/what-is.html> |
| 3 | - **Testing** <br>&emsp; + Write unit tests with `pytest`, stubbing Comprehend, Translate and DynamoDB with `botocore.stub.Stubber` <br>&emsp; + Test cases: empty input, text over 5,000 bytes, Vietnamese review, English review <br>&emsp; + Run locally with `sam local invoke` and `sam local start-api` <br> - Record encountered errors in `docs/troubleshooting-log.md` | 08/12/2026 | 08/12/2026 | <https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-local.html> |
| 4 | - **Negative review alerts** <br>&emsp; + Create an SNS topic with an email subscription <br>&emsp; + Write the `alert` Lambda: query the `sentiment` + `created_at` GSI to count negative reviews in the last 24 hours, compute the ratio and publish to SNS when it exceeds the threshold <br>&emsp; + Use EventBridge Scheduler to run the `alert` Lambda every hour <br> - **Practice:** Load sample negative reviews to verify the alert email | 09/12/2026 | 09/12/2026 | <https://docs.aws.amazon.com/sns/latest/dg/welcome.html> |
| 5 | - **Monitoring** <br>&emsp; + Enable X-Ray tracing for Lambda and API Gateway in the SAM template (`Tracing: Active`) <br>&emsp; + Create CloudWatch Alarms for Lambda errors, API Gateway 5XX errors and `/analyze` p95 latency above 2 seconds <br>&emsp; + Create a CloudWatch Dashboard tracking requests, errors, latency and Comprehend calls | 10/12/2026 | 10/12/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html> |
| 6 | - Re-measure the success criteria: `/analyze` response time (including when translation is needed), and use X-Ray traces to find the slowest step <br> - Check incurred costs in Cost Explorer and AWS Budgets <br> - Read ahead on S3 presigned URLs, SQS and Dead-Letter Queues to prepare for next week's batch pipeline <br> - Weekly wrap-up, update the error log | 11/12/2026 | 11/12/2026 | <https://docs.aws.amazon.com/xray/latest/devguide/aws-xray.html> |


### Week 11 Achievements:

* The `analyze` Lambda handles Vietnamese reviews: it detects the language, translates to English with Amazon Translate and then analyzes sentiment, storing both the original and translated text.
* Built a unit test suite for the `analyze` Lambda (empty input, over 5,000 bytes, Vietnamese, English) and ran it locally with the SAM CLI.
* Completed email alerts when the negative review ratio exceeds the threshold: EventBridge Scheduler → `alert` Lambda → SNS.
* Set up monitoring with X-Ray, CloudWatch Alarms and a CloudWatch Dashboard; `/analyze` still meets the under-2-second response criterion.
* Prepared knowledge of presigned URLs, SQS and DLQs for building the batch pipeline in Week 12.
