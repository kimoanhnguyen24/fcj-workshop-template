---
title: "Worklog Week 2"
date: 2026-10-05
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---


### Week 2 Objectives:

* Connect and get to know the members of First Cloud AI Journey.
* Learn how to manage costs on AWS with AWS Budgets and how to use AWS Support.
* Understand and practice access management with AWS IAM (users, groups, policies, roles).
* Understand and practice building network infrastructure with Amazon VPC and connecting via AWS Site-to-Site VPN.
* Understand and practice with Amazon EC2: launching, connecting to, and managing instances, and deploying applications.

### Tasks to be carried out this week:
| Day | Task | Start Date | End Date | Reference Material |
| --- | ---- | ---------- | -------- | ------------------ |
| Mon | - Learn the overview of AWS <br>&emsp; + Global infrastructure: Region, Availability Zone <br>&emsp; + Shared Responsibility Model <br> - Get familiar with the AWS Management Console: searching for and accessing services, choosing a Region <br> - Explore Budgets, Support, IAM, VPC, EC2 | 05/10/2026 | 05/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Tue | - Learn cost management with AWS Budgets <br>&emsp; + 4 budget types: Cost, Usage, RI, Savings Plans <br>&emsp; + How to set thresholds and configure alerts <br> - Learn about AWS Support <br>&emsp; + AWS Support plans <br>&emsp; + Types of support requests and severity levels <br> - **Hands-on:** Cost Management with AWS Budgets <br>&emsp; + Create a Cost Budget <br>&emsp; + Create a Usage Budget <br>&emsp; + Create an RI Budget <br>&emsp; + Create a Savings Plans Budget <br>&emsp; + Clean up resources <br> - **Hands-on:** AWS Support <br>&emsp; + Access AWS Support <br>&emsp; + Change the support plan <br>&emsp; + Create a support request and choose its severity level | 06/10/2026 | 06/10/2026 | <https://000007.awsfcaj.com/> <br> <https://000009.awsfcaj.com/> |
| Wed | - Learn AWS IAM <br>&emsp; + IAM Group, IAM User, IAM Policy, IAM Role <br>&emsp; + The Least Privilege principle <br>&emsp; + The switch role mechanism <br> - **Hands-on:** Managing Access Control with AWS IAM <br>&emsp; + Create an Admin Group and Admin User, and sign in as the Admin User <br>&emsp; + Create an Admin Role and an OperatorUser <br>&emsp; + Allow OperatorUser to switch roles, access the Console, and switch role <br>&emsp; + Clean up resources | 07/10/2026 | 07/10/2026 | <https://000002.awsfcaj.com/> |
| Thu | - Learn Amazon VPC <br>&emsp; + Subnet, Route Table, Internet Gateway, NAT Gateway <br>&emsp; + Security Group, Network ACL, VPC Resource Map <br> - Learn AWS Site-to-Site VPN <br>&emsp; + Virtual Private Gateway, Customer Gateway, VPN Connection <br> - **Hands-on:** Amazon VPC and AWS Site-to-Site VPN <br>&emsp; + Create a VPC, Subnet, Internet Gateway, Route Table, Security Group <br>&emsp; + Enable VPC Flow Logs <br>&emsp; + Create an EC2 server in the VPC and test connectivity <br>&emsp; + Create a NAT Gateway <br>&emsp; + Use Reachability Analyzer <br>&emsp; + Connect using AWS Systems Manager Session Manager <br>&emsp; + Monitoring and alerting with CloudWatch <br>&emsp; + Set up Site-to-Site VPN: Virtual Private Gateway, Customer Gateway, VPN Connection <br>&emsp; + Clean up resources | 08/10/2026 | 08/10/2026 | <https://000003.awsfcaj.com/> |
| Fri | - Learn Amazon EC2 <br>&emsp; + Instance types <br>&emsp; + EBS Snapshot and AMI <br>&emsp; + Key pairs and how to recover access to an instance <br>&emsp; + IAM Policies to limit EC2 cost and usage permissions (by Region, instance family, instance type, EBS volume type, IP, time) <br> - **Hands-on:** Introduction to Amazon EC2 <br>&emsp; + Create a VPC and Security Groups for a Linux instance and a Windows instance <br>&emsp; + Launch and connect to a Microsoft Windows Server 2025 instance <br>&emsp; + Launch and connect to an Amazon Linux instance <br>&emsp; + Change the instance type <br>&emsp; + Create and manage EBS Snapshots <br>&emsp; + Create a Custom AMI and launch an instance from it <br>&emsp; + Recover access to Windows and Linux instances <br>&emsp; + Deploy the AWS User Management application (LAMP, Node.js) on Amazon Linux 2023 and Windows <br>&emsp; + Limit EC2 cost and usage permissions with IAM <br>&emsp; + Clean up resources | 09/10/2026 | 09/10/2026 | <https://000004.awsfcaj.com/> |


### Week 2 Achievements:

* Understood and used AWS Budgets to manage costs:
  * Distinguished the 4 budget types: Cost, Usage, RI, Savings Plans
  * Created budgets and configured alert thresholds for when costs exceed the allowed amount
  * Cleaned up budgets after the hands-on lab

* Understood AWS Support and how to request assistance:
  * Distinguished the support plans and how to change a support plan
  * Learned the types of support requests
  * Created a support request and chose an appropriate severity level

* Mastered AWS IAM and practiced access control:
  * Distinguished IAM Group, IAM User, IAM Policy, IAM Role
  * Created an Admin Group and Admin User, and signed in as the Admin User
  * Created an Admin Role and an OperatorUser, and performed role switching
  * Applied the Least Privilege principle and used Roles to grant temporary permissions

* Understood and practiced building networks with Amazon VPC:
  * Subnet, Route Table, Internet Gateway, NAT Gateway
  * Protection layers in a VPC: Security Group and Network ACL
  * Enabled VPC Flow Logs, and used VPC Resource Map and Reachability Analyzer to inspect network flows
  * Deployed EC2 in a VPC and connected using Session Manager
  * Monitoring and alerting with CloudWatch

* Set up an AWS Site-to-Site VPN connection:
  * Created a Virtual Private Gateway, Customer Gateway, VPN Connection
  * Configured the Customer Gateway and consulted the VPN troubleshooting guide

* Practiced Amazon EC2:
  * Launched and connected to a Windows Server 2025 instance and an Amazon Linux instance
  * Changed the instance type
  * Created an EBS Snapshot, created a Custom AMI, and launched an instance from the AMI
  * Recovered access to Windows and Linux instances after losing the key pair

* Deployed the AWS User Management application (Node.js):
  * Installed LAMP Server, phpMyAdmin, and Node.js on Amazon Linux 2023
  * Installed XAMPP and Node.js on Windows Server
  * Deployed the application on both Linux and Windows

* Controlled EC2 cost and usage permissions with IAM Policies:
  * Restricted services by Region
  * Restricted by instance family and instance type
  * Restricted EBS volume types
  * Restricted resource deletion permissions by company IP and by time window

* Learned to clean up resources after each hands-on lab to avoid unexpected charges.