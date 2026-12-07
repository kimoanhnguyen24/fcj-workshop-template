---
title: "Week 9 Worklog"
date: 2026-11-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* Understand a complete Serverless microservices application architecture (workshop 066 - Theme Park).
* Use AWS SAM to package and deploy Serverless infrastructure (DynamoDB, Lambda, API Gateway).
* Host the front-end (Vue.js PWA) with AWS Amplify Console and CodeCommit.
* Push real-time data to the front-end using SNS, Lambda and AWS IoT topic.
* Process images with a Lambda Layer (OpenCV), triggered by S3 events.
* Review AWS Step Functions (workshop 047): Task, Choice, Retry, Catch, Parallel, Pause/Resume.

### Tasks to be carried out this week:
| Day | Task | Start Date | End Date | Reference Material |
| --- | ---- | ---------- | -------- | ------------------ |
| 2 | - Learn the architecture of workshop 066 <br>&emsp; + Theme park app: Vue.js (PWA) front-end on Amplify Console, back-end made of small Serverless services <br> - Learn AWS SAM <br>&emsp; + Open-source framework to deploy Serverless infrastructure from templates, using `sam package` and `sam deploy` <br> - **Practice:** Prepare and deploy the sample app <br>&emsp; + Create a VS Code instance (EC2) and CodeCommit repository `theme-park-frontend` <br>&emsp; + Front-end Deployment: push code to CodeCommit, set up continuous deployment with Amplify Console | 30/11/2026 | 30/11/2026 | <https://000066.awsfcaj.com/> |
| 3 | - Learn the back-end of the sample app <br>&emsp; + DynamoDB table of rides, Lambda scanning the table, API Gateway exposing a public HTTP endpoint <br> - **Practice:** Backend Deployment <br>&emsp; + Create S3 bucket `theme-park-sam-deploys-[accountid]` for SAM uploads <br>&emsp; + Deploy infrastructure with SAM (stack `theme-park-ride-times`) <br>&emsp; + Populate the DynamoDB table and test the configuration <br>&emsp; + Update the front-end config to call API Gateway and show the ride list | 01/12/2026 | 01/12/2026 | <https://000066.awsfcaj.com/> |
| 4 | - Learn the real-time ride wait time system <br>&emsp; + Traffic & Flow Controllers publish wait times to an SNS topic <br>&emsp; + Lambda parses the message, stores the latest record in DynamoDB and forwards it to an AWS IoT topic <br>&emsp; + Front-end receives data via the IoT topic; initial state is read from DynamoDB <br> - **Practice:** Implement ride times system <br>&emsp; + Set environment variables (Region, Account ID, IoT endpoint) <br>&emsp; + Deploy the back-end with SAM <br>&emsp; + Update the front-end to receive real-time wait times | 02/12/2026 | 02/12/2026 | <https://000066.awsfcaj.com/> |
| 5 | - Learn the on-ride photo processing feature <br>&emsp; + Chroma key (green screen removal) with the OpenCV library (Python) <br>&emsp; + Lambda Layer: packaging a library compiled for Amazon Linux 2 <br>&emsp; + Using different runtimes (Python and Node.js) for different tasks <br> - **Practice:** On-ride photo processing <br>&emsp; + Create Lambda Layer `python-opencv-37` <br>&emsp; + Create the Chroma Key and Photo-Compositing Lambda functions <br>&emsp; + Create Lambda `theme-park-photos-postprocess` with an S3 trigger (final bucket), saving image info to DynamoDB and notifying the IoT topic | 03/12/2026 | 03/12/2026 | <https://000066.awsfcaj.com/> |
| 6 | - **Practice:** Feature Testing <br>&emsp; + Take a photo in the app, verify the composite image and real-time notification <br> - Clean up workshop 066 resources <br>&emsp; + Delete S3 buckets, CloudFormation stacks, Lambda functions, CodeCommit repository, Amplify app <br> - Review workshop 047 (AWS Step Functions) <br>&emsp; + Revisit Task, Choice, Parallel states, Pause/Resume, Retry and Catch <br>&emsp; + Quickly redo CloudShell, SAM and state machine steps to reinforce knowledge <br>&emsp; + Clean up workshop 047 resources | 04/12/2026 | 04/12/2026 | <https://000066.awsfcaj.com/> <br> <https://000047.awsfcaj.com/> |


### Week 9 Achievements:

* Understood a complete Serverless application architecture:
  * Vue.js (PWA) front-end hosted on Amplify Console with CodeCommit
  * Back-end of DynamoDB, Lambda, API Gateway deployed with AWS SAM
* Understood real-time data delivery to the front-end: SNS, Lambda, DynamoDB and AWS IoT topic.
* Used Lambda Layers (OpenCV) and S3 event triggers to build a multi-step image processing pipeline.
* Reinforced Step Functions knowledge: Task, Choice, Parallel, Pause/Resume, Retry and Catch.
* Completed the workshop 066 (Theme Park) lab, reviewed workshop 047, and cleaned up resources.
