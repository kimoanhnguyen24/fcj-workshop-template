---
title: "Week 8 Worklog"
date: 2026-11-23
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Understand how to optimize EC2 cost by automatically stopping/starting instances on a schedule with AWS Lambda and Amazon EventBridge.
* Use Tags to filter resources and create a least-privilege IAM Role for Lambda.
* Send status notifications to Slack through an Incoming Webhook.
* Understand AWS AI services: Amazon Polly (text-to-speech), Amazon Rekognition (object and face recognition) and Amazon Lex (chatbot).
* Integrate AI services into an application using the AWS CLI, SDK and Lambda.
* Complete the labs of workshops 022 and 056 to verify the knowledge.

### Tasks to be carried out this week:
| Day | Task | Start Date | End Date | Reference Material |
| --- | ---- | ---------- | -------- | ------------------ |
| 2 | - Learn the EC2 cost-optimization architecture with Lambda <br>&emsp; + Automatically stop instances outside working hours and start them when needed <br>&emsp; + Lambda scans instances by Tag and reports the result to Slack <br> - **Practice:** Prepare the environment <br>&emsp; + Create VPC and Security Group <br>&emsp; + Create EC2 instance `lambda-lab-instance` <br>&emsp; + Create a Slack Incoming Webhook <br> - Learn to group resources with Tags <br>&emsp; + Add Tag `environment_auto = true` to target instances | 23/11/2026 | 23/11/2026 | <https://000022.awsfcaj.com/> |
| 3 | - Learn IAM Role for Lambda <br>&emsp; + Trusted entity is Lambda, with `AmazonEC2FullAccess` and `CloudWatchFullAccessV2` <br>&emsp; + Apply Least Privilege in real deployments <br> - Learn Lambda scheduling <br>&emsp; + Rate-based schedule (used in the lab for easy testing) vs Cron-based schedule (used in production, e.g. start 8 AM, stop 6 PM Mon-Fri) <br> - **Practice:** Lambda auto stop/start <br>&emsp; + Create IAM Role `dc-common-lambda-role` <br>&emsp; + Create Lambda `dc-common-lambda-auto-stop` and `dc-common-lambda-auto-start` (Python) using boto3, reading env var `environment_auto`, sending Slack notifications <br>&emsp; + Test with events `instance-start`, `instance-stop`, check instance state and Slack messages <br>&emsp; + Clean up workshop 022 resources | 24/11/2026 | 24/11/2026 | <https://000022.awsfcaj.com/> |
| 4 | - Learn Amazon Polly <br>&emsp; + Text-to-speech, choosing voices and languages <br>&emsp; + Speech Marks: word/sentence timing to sync with displayed content <br> - **Practice:** Adding Speech Using Amazon Polly <br>&emsp; + Prepare the environment and tools <br>&emsp; + Explore the Amazon Polly console <br>&emsp; + Generate speech and Speech Marks with the AWS CLI <br>&emsp; + Generate speech with the AWS SDK for Java | 25/11/2026 | 25/11/2026 | <https://000056.awsfcaj.com/> |
| 5 | - Learn Amazon Rekognition <br>&emsp; + Detect objects (labels) in images <br>&emsp; + Recognize and compare faces using a Face Collection <br> - **Practice:** Adding Object Recognition Using Amazon Rekognition <br>&emsp; + Prepare the environment <br>&emsp; + Detect objects in images <br>&emsp; + Facial recognition <br>&emsp; + Experiment with the People Finder application | 26/11/2026 | 26/11/2026 | <https://000056.awsfcaj.com/> |
| 6 | - Learn Amazon Lex <br>&emsp; + Bot, Intent, Sample utterances, Slots and Slot types (e.g. `AMAZON.City`) <br>&emsp; + Confirmation and Lambda fulfillment <br> - **Practice:** Adding a Chat Bot Using Amazon Lex <br>&emsp; + Deploy the TravelBuddy application and APIs <br>&emsp; + Create the Lex bot, add slots `destinationCity`, `originCity`, `date` and sample utterances <br>&emsp; + Create Lambda handler `TripSearchLexBot` (Node.js) to search flights, update the bot to use Lambda fulfillment <br>&emsp; + Publish the bot and integrate it into the website <br> - Do the challenge exercises and clean up workshop 056 resources | 27/11/2026 | 27/11/2026 | <https://000056.awsfcaj.com/> |


### Week 8 Achievements:

* Understood how to optimize EC2 cost with Lambda:
  * Use Tag `environment_auto` to select instances for auto stop/start
  * Lambda uses a dedicated IAM Role and sends status notifications to Slack
  * Distinguish Rate-based schedule (testing) from Cron-based schedule (production)
* Understood and used three AWS AI services:
  * Amazon Polly: generate speech and Speech Marks via Console, CLI, SDK
  * Amazon Rekognition: object detection and facial recognition
  * Amazon Lex: build a chatbot with Intents, Slots and Lambda fulfillment
* Integrated AI services into a Serverless web app (TravelBuddy) through API Gateway and Lambda.
* Completed the labs of workshop 022 (EC2 cost optimization with Lambda) and workshop 056 (Polly, Rekognition, Lex) and cleaned up resources after each workshop.
