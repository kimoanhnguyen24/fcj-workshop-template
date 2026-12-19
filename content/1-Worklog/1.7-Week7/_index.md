---
title: "Worklog Week 7"
date: 2026-11-09
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Understand the concept of Service Orchestration and the role of AWS Step Functions.
* Understand the state types in Step Functions: Task, Choice, Parallel, and the Pause/Resume mechanism with `waitForTaskToken`.
* Know how to handle errors in a workflow with Retry and Catch.
* Understand AWS CloudFormation and how to describe infrastructure with templates (Infrastructure as Code).
* Understand the advanced features of CloudFormation: Custom Resources, Mappings, StackSets, and Drift Detection.
* Complete the labs of workshops 047 and 037 to verify the knowledge.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2 | - Learn about Service Orchestration <br>&emsp; + Coordinating multiple services into one workflow instead of letting services call each other directly <br>&emsp; + Benefits of using AWS Step Functions (state machine, visualization, debugging, auditing) <br> - Learn about the business domain and the workflow details of workshop 047 <br> - **Practice:** Prepare the environment <br>&emsp; + Create a Cloud9 instance <br>&emsp; + Create the sample services (two services written with Lambda) <br>&emsp; + Test the sample services: Account Application and Data Checking | 09/11/2026 | 09/11/2026 | <https://000047.awsfcaj.com/> |
| 3 | - Learn about AWS Step Functions <br>&emsp; + State machine and the Amazon States Language <br>&emsp; + Task state used to invoke a Lambda function <br> - Learn about permissions for the state machine <br>&emsp; + The state machine needs an IAM role with permission to invoke Lambda <br> - Learn about State Input/Output <br>&emsp; + How data is passed between states, and how to filter and transform input/output <br> - Learn about the Choice state <br>&emsp; + Logical branching based on conditions on the data <br> - **Practice:** Dispatch Service <br>&emsp; + Initialize the workflow and check it with the Step Functions console <br>&emsp; + Update the workflow to use Task states <br>&emsp; + Delete the old state machine, update the SAM template to grant permissions, and test again <br>&emsp; + Update State Input/Output and add a Choice state, then test the workflow | 10/11/2026 | 10/11/2026 | <https://000047.awsfcaj.com/> |
| 4 | - Learn about Pause/Resume in a workflow <br>&emsp; + Token and callback mechanism with `waitForTaskToken` <br>&emsp; + Pausing the workflow to wait for an external process to complete <br> - Learn about error handling <br>&emsp; + Retry: try again on transient errors <br>&emsp; + Catch: catch errors and move to another handling branch <br> - Learn about the Parallel state <br>&emsp; + Running multiple branches in parallel within the same workflow <br> - **Practice:** Improve Workflow <br>&emsp; + Trigger the workflow, add a pause step to wait for the check to complete, and finalize the workflow <br>&emsp; + Add Retry and Catch, and test the error cases <br>&emsp; + Update the workflow to use a Parallel state and check the results <br>&emsp; + Clean up the resources of workshop 047 | 11/11/2026 | 11/11/2026 | <https://000047.awsfcaj.com/> |
| 5 | - Learn about AWS CloudFormation <br>&emsp; + Infrastructure as Code: describe resources with a template, then create and manage them as stacks <br>&emsp; + CloudFormation is free; you only pay for the resources it creates <br> - Learn about AWS CloudShell <br>&emsp; + A browser-based shell with the AWS CLI built in <br>&emsp; + Automatically inherits the IAM permissions of the signed-in user, with no VPC/Subnet configuration needed as with Cloud9 <br> - **Practice:** Preparation and basic CloudFormation <br>&emsp; + Create an IAM user for the workshop <br>&emsp; + Open CloudShell <br>&emsp; + Write the first CloudFormation template and create a stack | 12/11/2026 | 12/11/2026 | <https://000037.awsfcaj.com/> |
| 6 | - Learn about Custom Resources <br>&emsp; + Using Lambda to run logic that CloudFormation does not support natively <br> - Learn about Mappings and StackSets <br>&emsp; + Mappings: look up values by a condition such as the Region <br>&emsp; + StackSets: deploy one template to multiple Regions or multiple accounts <br> - Learn about Drift Detection <br>&emsp; + Detecting resources that were changed manually compared with the original template <br> - **Practice:** Advanced CloudFormation <br>&emsp; + Create the Lambda function for the Custom Resource, create the stack, and connect to the EC2 instance <br>&emsp; + Practice Mappings and StackSets <br>&emsp; + Practice Drift Detection <br>&emsp; + Clean up the resources of workshop 037 | 13/11/2026 | 13/11/2026 | <https://000037.awsfcaj.com/> |


### Week 7 Achievements:

* Understood Service Orchestration and how AWS Step Functions coordinates services:
  * The Task state invokes Lambda, the Choice state branches, and the Parallel state runs branches in parallel
  * Pause/Resume with `waitForTaskToken` to wait for an external process
  * Retry and Catch to handle errors in a workflow
* Knew how to use the Step Functions console to visualize, debug, and test a workflow.
* Understood AWS CloudFormation and how to describe, create, and manage infrastructure with templates as stacks.
* Grasped the advanced features: Custom Resources, Mappings, StackSets, and Drift Detection.
* Knew how to use AWS CloudShell instead of Cloud9 for faster and safer practice.
* Completed the labs of workshop 047 (Step Functions) and workshop 037 (CloudFormation), and cleaned up resources after each workshop.
