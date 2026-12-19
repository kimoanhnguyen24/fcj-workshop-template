---
title: "Week 12 Worklog"
date: 2026-12-14
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 Objectives:

* Build the batch pipeline for CSV processing: presigned URL, S3 Event, SQS + DLQ, and a `batch` Lambda calling `BatchDetectSentiment`.
* Ensure idempotent processing, and skip and log invalid rows.
* Build the data read APIs: review list by sentiment/product, per-product statistics, and daily trend.
* Build the static web frontend (login, review entry, CSV upload, charts) and publish it through S3 + CloudFront (OAC).

### Tasks to be carried out this week:
| Day | Task | Start Date | End Date | Reference Material |
| --- | ---- | ---------- | -------- | ------------------ |
| 2 | - **Step 3: Batch pipeline (1/2)** <br>&emsp; + Create the `/upload-url` API that returns a presigned URL for uploading CSV files to S3 <br>&emsp; + Create the upload S3 bucket with Block Public Access and SSE encryption <br>&emsp; + Configure S3 Events to send to an SQS queue, with a Dead-Letter Queue (`maxReceiveCount` = 3) | 14/12/2026 | 14/12/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html> |
| 3 | - **Step 3: Batch pipeline (2/2)** <br>&emsp; + Write the `batch` Lambda: read the CSV, validate each row, group into batches of 25 texts and call `BatchDetectSentiment` <br>&emsp; + Write to DynamoDB with batch write <br>&emsp; + Idempotent processing (re-running does not create duplicates), skip invalid rows and log them <br> - **Practice:** Test with a valid CSV, a CSV with missing columns, empty text, and text over 5,000 bytes | 15/12/2026 | 15/12/2026 | <https://docs.aws.amazon.com/comprehend/latest/APIReference/API_BatchDetectSentiment.html> |
| 4 | - **Step 4: Data read API** <br>&emsp; + `GET /reviews?sentiment=NEGATIVE&product_id=...` queried through the GSIs <br>&emsp; + `GET /stats/products`: review count and sentiment ratio per product <br>&emsp; + `GET /stats/trend?days=30`: daily sentiment trend <br> - Test the APIs with `curl` using a Cognito token | 16/12/2026 | 16/12/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.html> |
| 5 | - **Step 5: Frontend (1/2)** <br>&emsp; + Create the static website (plain HTML/JS or React): Cognito login, review entry form, CSV upload via presigned URL <br>&emsp; + Negative review table and per-product and trend charts with Chart.js | 17/12/2026 | 17/12/2026 | <https://www.chartjs.org/docs/latest/> |
| 6 | - **Step 5: Frontend (2/2)** <br>&emsp; + Host the site on private S3 and serve it through CloudFront with Origin Access Control (OAC) <br>&emsp; + Change the API CORS setting from `*` to the CloudFront domain <br> - **Practice:** Test the whole flow through the web interface <br> - Weekly wrap-up, update the error log | 18/12/2026 | 18/12/2026 | <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html> |


### Week 12 Achievements:

* Completed the batch pipeline: S3 presigned URL → S3 Event → SQS (with DLQ) → `batch` Lambda → DynamoDB.
* Idempotent processing, with invalid rows (missing columns, empty text, text over 5,000 bytes) skipped and logged.
* Completed 3 data read APIs (`/reviews`, `/stats/products`, `/stats/trend`) using GSI queries, without needing Athena or QuickSight.
* Completed the static web frontend and published it through private S3 + CloudFront (OAC); CORS restricted to the CloudFront domain.
* Kept updating the error log for the Troubleshooting & Reflection section.
