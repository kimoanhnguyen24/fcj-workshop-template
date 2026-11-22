---
title: "Blog 2"
date: 2026-11-19
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Optimizing Costs for a Document Translation System on AWS

An automated translation system looks very cheap during testing, but as the volume of documents grows, the end-of-month bill is no longer a number you can ignore. This article summarizes the decisions that help keep the costs of a translation pipeline built on Amazon S3, SQS, Lambda, and Amazon Translate under control, along with a hands-on section in the AWS Console.

## Cost Is Driven by Character Count

Amazon Translate charges by the number of characters translated each month, and whitespace counts too. The standard price is currently 15 USD per million characters. So the first way to save money is to avoid sending characters that don't need translating: remove email signatures, repeated passages, and text already in the target language, and store frequently used phrases (product names, standard greetings) in a DynamoDB table so you can retrieve them next time instead of translating them again.

## How You Call Translation Determines Your Bill

For the same number of characters, the price can differ depending on how you call the service. Standard text translation and batch document translation both cost 15 USD per million characters, with a free tier of 2 million characters per month for 12 months. Real-time document translation for text and HTML has no free tier, and Word (docx) files are charged at 30 USD per million characters. Customization with your own parallel data (Active Custom Translation) is even more expensive, at 60 USD per million characters.

Suppose you translate 500 documents per month, each with 5,000 characters, which is 2.5 million characters:

- Batch translation, where the free tier applies, so you only pay for the excess: about 7.5 USD.
- Real-time text document translation: about 37.5 USD.
- Real-time Word file translation: about 75 USD.

This is a calculation based on the price list, not a measured figure.

The free tier should also be interpreted with caution. Since July 15, 2025, new accounts use a credit-based model instead of the old approach, and the free plan ends after six months or when the credits run out, whichever comes first. Check your own account instead of assuming you have 2 million free characters.

If you only need to keep a few dozen terms consistent, such as "serverless" or "bucket", a custom terminology list (Custom Terminology) is much lighter than the expensive customization option. You should check the current price list to see whether it carries any extra charge.

## Watch Out for Three Sources of Waste in a Serverless Architecture

Lambda, SQS, DynamoDB, and S3 only cost money when there is work to do, but there are still three places where unexpected costs can arise:

1. **Accidental loops:** if the same bucket is used for both input and output and the event notification doesn't filter by the input folder, a file that has just been translated will trigger the translation function again. Restrict notifications to the prefix of the input folder.
2. **Retries that cost money:** if the function finishes translating and then fails at a later step, SQS will return the message to the queue and translate again. Limit the number of retries, route failures to a dead-letter queue, and check whether a translation already exists before calling the translation service. This is an inference from how the services operate, so you should verify it by deliberately causing a failure and counting the actual number of translations.
3. **Forgotten resources:** according to AWS Builder Center, a forgotten NAT gateway keeps incurring charges no matter how generous the Free Tier is. Vector search services can also have baseline costs, so estimate them in advance and delete them after testing.

## Data Needs an Expiration Date

Old input files should be deleted automatically using an S3 Lifecycle rule. Lambda's CloudWatch logs never expire by default, so set a reasonable retention period. For Lambda, allocate just enough memory and set a reasonable maximum runtime so that a failing function doesn't run forever.

## Measure Before You Optimize

Create a budget alert from the start (AWS also recommends this for new accounts), check Cost Explorer weekly, and build an estimate with the AWS Pricing Calculator for your specific scenario. With the free plan, also note that when the plan ends, AWS closes the account and you have 90 days to upgrade and restore your resources before they are permanently deleted.

## Hands-On in the AWS Console

Step 1: Check your account type and credits

1. Sign in to the AWS Console and find Billing and Cost Management.
2. In the left-hand menu, open Credits.
3. View the credit balance and the expiration date of each credit.

![Credit balance and expiration dates in the Billing console](/images/3-BlogPosted/View_Credits.png)

Step 2: Create a budget alert

1. In Billing and Cost Management, choose Budgets, then Create budget.
2. Choose Use a template (simplified), then choose Monthly cost budget.
3. Name the budget (the name must be unique within the account), enter the maximum monthly amount, and the email address that will receive alerts.
4. Click Create budget and check that the budget appears in the list.

![Creating a monthly cost budget in AWS Budgets](/images/3-BlogPosted/Create_Budget.png)

Step 3: View costs by service with Cost Explorer

1. In Billing and Cost Management, open Cost Explorer. On first use, you may need to enable the feature and wait for a while for the data to appear.
2. Set the time range to the current month.
3. In the Group by section, choose Service.
4. Observe which service accounts for the most cost.

![Cost by service in Cost Explorer](/images/3-BlogPosted/Cost_Explorer.png)

![Monthly cost estimate in AWS Pricing Calculator](/images/3-BlogPosted/Pricing_Calculator.png)

Step 4: Build an estimate with the AWS Pricing Calculator

1. Open the AWS Pricing Calculator page (calculator.aws) and choose Create estimate.
2. Search for Amazon Translate, choose Configure, and select the Region you are using.
3. Enter the number of characters translated per month according to your scenario, for example the number of documents multiplied by the average number of characters. Field names may differ depending on the interface version.
4. Click Add to my estimate, then add the remaining services one by one: Lambda, S3, SQS, DynamoDB, CloudWatch.
5. View the monthly summary, then save it and copy the share link to include in your documentation.

![Monthly cost estimate in AWS Pricing Calculator](/images/3-BlogPosted/Pricing_Calculator2.png)

Step 5: Restrict S3 notifications to the input folder

1. Open S3, choose the project's bucket, and go to the Properties tab.
2. Scroll down to the Event notifications section.
3. Check that the existing notification filters by the input/ prefix and that its destination is the SQS queue.

![S3 lifecycle rule for the input/ prefix](/images/3-BlogPosted/S3_Lifecycle_Rule.png)

Step 6: Set a lifecycle rule for input files

1. In the bucket, open the Management tab and choose Create lifecycle rule.
2. Name the rule, and under scope, choose to limit it with a filter and enter the input/ prefix.
3. Under actions, choose to delete the current version of objects after a number of days you decide (for example 30 days), and it is also advisable to select cleaning up incomplete multipart uploads.
4. Read the warning carefully, confirm, and click Create rule.

![Lambda log retention setting in CloudWatch](/images/3-BlogPosted/Log_Retention.png)

## REFERENCES

- Official pricing page, the main source for the 15 USD per million characters rate, character-based billing (including whitespace), and the free tier: https://aws.amazon.com/translate/pricing
- TrustRadius, showing the Standard tier at 15 USD and Active Custom Translation at 60 USD per million characters: https://www.trustradius.com/compare-products/amazon-translate
- The free plan expires after 6 months or when credits run out: https://aws.amazon.com/about-aws/whats-new/2025/07/aws-free-tier-credits-month-free-plan
- AWS News Blog, the credit program of up to 200 USD: https://aws.amazon.com/blogs/aws/aws-free-tier-update-new-customers-can-get-started-and-explore-aws-with-up-to-200-in-credits
- AWS Billing documentation, describing the Free account plan: https://docs.aws.amazon.com/en_us/awsaccountbilling/latest/aboutv2/free-tier.html
- Rackspace, the account is closed when the plan ends, and the alert milestones: https://spot.rackspace.com/blog/aws-free-tier
- The 90-day period to upgrade before data is deleted: https://dev.to/aws-builders/whats-new-in-aws-free-tier-2025-2ba5
- New accounts moving to the credit-based model: https://builder.aws.com/content/2zmBcwokU8Y0C1zacGmXsRDpXP6/aws-free-tier-unlock-dollar200-in-free-credits-for-new-users