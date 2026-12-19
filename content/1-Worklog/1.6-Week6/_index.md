---
title: "Worklog Week 6"
date: 2026-11-02
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Understand IAM users, IAM roles and policies, and the difference between access keys (long-term) and temporary credentials issued by STS.
* Understand why access keys should not be placed in code and why an IAM role attached to EC2 is preferred.
* Understand how to host a static web application (Single Page Application) on Amazon S3.
* Understand Amazon API Gateway, Lambda proxy integration and CORS.
* Understand the flow of a Serverless application: S3, API Gateway, Lambda, DynamoDB.
* Complete the labs of workshops 048 and 135 to verify the knowledge.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2 | - Learn about AWS IAM <br>&emsp; + IAM User, IAM Policy (for example `AmazonS3FullAccess`), IAM Role (trust policy and permission policy) <br>&emsp; + The Least Privilege principle <br> - Learn about access keys <br>&emsp; + Long-term credentials; the secret access key is shown only once when it is created <br> - **Practice:** preparation and creating an access key <br>&emsp; + Create an EC2 instance and the S3 bucket `s3-instancerole-001` <br>&emsp; + Create the IAM user `iamaccesskey` (programmatic access) with `AmazonS3FullAccess`, then save the access key ID and secret access key | 02/11/2026 | 02/11/2026 | <https://000048.awsfcaj.com/> |
| 3 | - Learn about the risks of access keys <br>&emsp; + Easily leaked when code is pushed to GitHub, and the application runs with the full permissions of the user <br> - Learn about IAM roles for EC2 <br>&emsp; + Instance profile, EC2 metadata, and STS issuing temporary credentials that have an expiration time and are refreshed automatically <br>&emsp; + How the AWS SDK finds credentials by itself, so `aws configure` is not needed <br> - **Practice:** compare access key and IAM role <br>&emsp; + Upload a file to S3 with a boto3 script that uses an access key <br>&emsp; + Create the IAM role `ec2roles3upload` (EC2 use case, `AmazonS3FullAccess`) and attach it to the EC2 instance <br>&emsp; + Upload again with a script that has no key, check the temporary credentials through EC2 metadata, and run `aws s3 ls` <br>&emsp; + Clean up: EC2 instance, S3 bucket, IAM user and IAM role | 03/11/2026 | 03/11/2026 | <https://000048.awsfcaj.com/> |
| 4 | - Learn about the architecture of workshop 135 <br>&emsp; + The front-end on S3 calls Lambda through API Gateway, reusing the resources of workshops 133 and 134 <br> - Learn about S3 Static website hosting <br>&emsp; + Requires turning off Block Public Access and adding a bucket policy for `s3:GetObject` <br>&emsp; + Set the error document to `index.html` so the Single Page Application does not return 404 on reload <br>&emsp; + Account Regional namespace versus Global namespace <br> - Learn about Lambda proxy integration <br>&emsp; + User data is in `event["body"]` as a JSON string, so `json.loads` is required <br> - **Practice:** Front-end Deployment <br>&emsp; + Create the bucket `fcajdmswebstore`, enable Static website hosting, and add the bucket policy <br>&emsp; + Run `npm run build`, upload `dist` to S3 with `aws s3 cp`, open the website endpoint and sign in <br>&emsp; + Update the Lambda function `upload_document` to use `json.loads(event["body"])` | 04/11/2026 | 04/11/2026 | <https://000135.awsfcaj.com/> |
| 5 | - Learn about Amazon API Gateway <br>&emsp; + Resource, method, integration, stage, Invoke URL <br>&emsp; + API Gateway automatically grants permission to invoke Lambda when a method is created <br> - Learn about CORS <br>&emsp; + Browsers block cross-origin requests, and the preflight request uses the OPTIONS method <br>&emsp; + Enable CORS creates OPTIONS, while the CORS headers of the actual request are returned by Lambda <br> - **Practice:** Config API Gateway <br>&emsp; + Create the REST API `fcaj-dms-api` (Regional) with `/docs` (POST) and `/docs/{id}` (GET, DELETE) integrated with the 3 Lambda functions, with Lambda proxy integration turned on <br>&emsp; + Add the query string `file` for DELETE and enable CORS for both resources <br>&emsp; + Deploy the `dev` stage and note down the Invoke URL | 05/11/2026 | 05/11/2026 | <https://000135.awsfcaj.com/> |
| 6 | - Learn about testing and troubleshooting <br>&emsp; + 502 error when Lambda cannot process the request (for example, a missing `file` parameter) <br>&emsp; + The 404 error when reloading an SPA path and the CORS error on the Search box (the search API comes in workshop 138) are both expected <br> - **Practice:** Testing and clean up <br>&emsp; + Test the read, write and delete APIs with Postman and check the **Documents** DynamoDB table <br>&emsp; + Update `APP_API_URL` and `Upload.jsx`, rebuild, then test upload, list, delete and download on the front-end and check DynamoDB and S3 <br>&emsp; + Clean up: API Gateway, 3 Lambda functions, DynamoDB table, S3 bucket, Amplify sandbox (`npx ampx sandbox delete`) | 06/11/2026 | 06/11/2026 | <https://000135.awsfcaj.com/> |


### Week 6 Achievements:

* Understood IAM and the two ways to grant permissions to an application:
  * An access key is a long-term credential that is easily leaked, so it should not be placed in code
  * An IAM role on EC2 uses temporary credentials issued by STS that refresh automatically, which is safer
* Understood how to host a static website on S3 and handle routing for a Single Page Application.
* Understood API Gateway and Lambda proxy integration: the resource, method and stage structure, and how request data reaches Lambda.
* Understood CORS and how to handle common errors (502, 404, CORS).
* Understood the flow of the Serverless application, and that the API currently has no authentication and will be protected in later workshops.
* Completed the labs of workshop 048 (access key, IAM role) and workshop 135 (S3, API Gateway, Postman, front-end) and cleaned up resources to prepare for workshop 136.