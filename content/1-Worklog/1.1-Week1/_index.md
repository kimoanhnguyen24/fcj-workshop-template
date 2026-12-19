---
title: "Worklog Week 1"
date: 2026-10-01
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Week 1 Objectives:

* Understand how the current AWS Free Tier works: the credit-based model (up to $200), the choice between Free plan and Paid plan, and the two sign-up options (new and advanced).
* Create an AWS account, claim the $100 sign-up credit, and secure the account (MFA/passkey, admin user, AWS Budgets).
* Complete the 5 "Explore AWS" activities to earn up to $100 in additional credits: EC2, Bedrock, Budgets, Lambda, RDS.
* Learn which services can quickly drain credits on the Free plan, read the FAQ, and review the AWS learning roadmap with the Free Tier.

### Tasks to be carried out this week:

| Day | Task | Start Date | End Date | Reference Material |
| --- | ---- | ---------- | -------- | ------------------ |
| Thu | - Learn about the AWS Free Tier: what's new in 2025–2026 <br>&emsp; + Credit-based model replacing the old 12-month Free Tier, applicable only to accounts created on or after 15/07/2025 <br>&emsp; + Up to $200 in credits: $100 at sign-up plus up to $100 from 5 activities ($20 each) <br>&emsp; + 30+ Always Free services <br>&emsp; + Two sign-up options: "Sign up for AWS (new)" and "Sign up for AWS (advanced)" <br> - Compare the Free plan and the Paid plan, and decide which fits learning purposes <br>&emsp; + Free plan: no charges, up to 6 months, limited to a subset of services <br>&emsp; + Paid plan: full access to all services, standard pricing after credits are used <br> - **Hands-on (Account Creation & Free Tier lab):** <br>&emsp; + Sign up for an AWS account and claim the first $100 credit <br>&emsp; + Enable MFA/passkey, create an admin user <br>&emsp; + Set up AWS Budgets | 01/10/2026 | 01/10/2026 | <https://000001.awsfcaj.com/> |
| Fri | - **Hands-on: the 5 "Explore AWS" activities:** <br>&emsp; + Task 1: Launch an EC2 instance (instance `Test Instance`, key pair `first-kp`, `.pem`), then terminate it <br>&emsp; + Task 2: Amazon Bedrock Playground (Claude 3 Haiku model, submit use case details, write and run a test prompt); if it returns an error, raise an AWS Support case (Account Activation / Bedrock Allowlisting) <br>&emsp; + Task 3: Set up a cost budget with AWS Budgets <br>&emsp; + Task 4: Create a web app with AWS Lambda ("Getting started with Lambda HTTP" blueprint), then delete the function <br>&emsp; + Task 5: Create an Amazon RDS database (Easy create, Aurora PostgreSQL Compatible), then delete the instance and cluster <br> - Check credits in the Billing Console <br> - Review the services to avoid on the Free plan, the FAQ and the AWS learning roadmap with the Free Tier to plan upcoming study | 02/10/2026 | 02/10/2026 | <https://000001.awsfcaj.com/> |

### Week 1 Achievements:

- Understood the current AWS Free Tier model:

  - Credit-based model replacing the old 12-month Free Tier, applicable to accounts created on or after 15/07/2025
  - Up to $200 in credits ($100 at sign-up and up to $100 from 5 activities)
  - 30+ Always Free services

- Distinguished between the Free plan and the Paid plan, and learned how to choose the right plan for learning purposes.

- Learned about the two AWS sign-up options: the new sign-up (login with Google, GitHub, Apple, or Amazon, resources organized in projects, spend limits) and the advanced sign-up (root user, full control).

- Successfully created an AWS account and received the $100 sign-up credit, along with basic security setup:

  - MFA/passkey
  - Admin user
  - AWS Budgets to monitor costs

- Completed the 5 "Explore AWS" activities and cleaned up resources after each one:

  - EC2: launched an instance with a key pair, then terminated it
  - Bedrock: used the Claude 3 Haiku model in the Playground
  - Budgets: created a cost budget with email notifications
  - Lambda: created a web app from the HTTP blueprint, then deleted the function
  - RDS: created an Aurora PostgreSQL Compatible database, then deleted the instance and cluster

- Learned how to check credits in the Billing Console and how to raise an AWS Support case when the Bedrock task returns an authorization error.

- Learned which services to avoid on the Free plan, reviewed the FAQ, and gained a learning roadmap with the Free Tier for the coming weeks.