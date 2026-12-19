---
title: "Blog 3"
date: 2026-12-16
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Putting a Personal Website Online with Just Amazon S3

You have just finished a portfolio page in HTML and CSS. It looks great on your computer, but how do you let other people open it? Many would immediately think of renting a VPS or an Amazon EC2 instance, installing Nginx, opening network ports and keeping the machine running day and night.

For a static website, that is far more than you need. The server does not process any logic or query a database. It only sends a few fixed files to the browser exactly as they are. **Amazon S3 (Simple Storage Service)** can do this without any server for you to manage.

This post walks through four steps: creating a bucket, enabling website hosting, granting read access and checking the result. It ends with the limitations you should know before using this setup for real.


The whole system has a single component: one bucket that both stores the files and serves the website to visitors.

## Step 1: Create a bucket and upload the files

S3 is an object storage service. Each file is an **object**, kept in a container called a **bucket**. With S3 Standard, data is stored redundantly across multiple Availability Zones, so you do not have to handle hardware backups yourself.

A bucket name must be unique, and it is best to use only lowercase letters, numbers and hyphens. For this experiment, I created the bucket `oanh-portfolio-2026` in the Singapore Region (`ap-southeast-1`) to be close to visitors in Vietnam.

The whole test site consists of just `index.html` and `error.html`, 411 bytes in total.

![Upload status of index.html and error.html in the oanh-portfolio-2026 bucket](/images/3-BlogPosted/S3_Upload_Status.png)

## Step 2: Enable Static website hosting

After the upload, the bucket is still only a place to keep files. To make it work as a website, open the **Properties** tab, enable **Static website hosting**, choose **Host a static website** and specify two files:

- **Index document** (`index.html`): the page returned when a visitor opens the root URL.
- **Error document** (`error.html`): the page shown when an error occurs, such as a mistyped address, instead of the plain default error page.

![Static website hosting configuration with index.html and error.html](/images/3-BlogPosted/S3_Edit_Website_Hosting.png)

Once you save, AWS immediately gives the bucket its own web address (the **Bucket website endpoint**):

`http://oanh-portfolio-2026.s3-website-ap-southeast-1.amazonaws.com`

![Bucket website endpoint created in the ap-southeast-1 Region](/images/3-BlogPosted/S3_Website_Endpoint.png)

## Step 3: Grant public read access

If you open the new address now, you will very likely get a `403 Forbidden` error. Do not assume you have misconfigured something. New buckets have **Block all public access** turned on by default to prevent accidental data exposure. Enabling website hosting does **not** mean outsiders are allowed to read your files.

You need to do two things:

1. In the **Permissions** tab, turn off **Block all public access** for this bucket. If your account also blocks public access at the account level, you need to adjust that setting too.
2. Attach the following **Bucket policy**:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::oanh-portfolio-2026/*"
    }
  ]
}
```

![Bucket policy granting only public s3:GetObject access for the website](/images/3-BlogPosted/S3_Bucket_Policy.png)

This policy follows the principle of **least privilege**: anyone can read the files, but no one is allowed to list, overwrite or delete them. Because every object in the bucket is public, only put things there that you are happy for the whole world to see.

## Step 4: Check the result

Reload the page. The 403 error is gone and your website appears, served directly from Amazon S3.

![The static website served directly from Amazon S3 in a browser](/images/3-BlogPosted/S3_Website_Result.png)

Also try an address that does not exist, such as `/abc`, to make sure `error.html` works.

## Limitations to know

- **Static content only.** S3 does not run server-side code. For a contact form or dynamic data, the JavaScript on your page has to call an external API, for example Amazon API Gateway combined with AWS Lambda.
- **Website endpoints support HTTP only.** The approach in this post suits learning and demos. For real use, place **Amazon CloudFront** in front to get HTTPS, and add **Amazon Route 53** if you use a custom domain.
- **To keep the bucket private**, use CloudFront with **Origin Access Control (OAC)**. Note that OAC does not work with a website endpoint. You must point to the bucket's REST endpoint and reconfigure the default page and error pages in CloudFront.
- **For automatic deployment from Git**, consider **AWS Amplify Hosting**.

The diagram below shows how this setup can be extended: CloudFront sits in front of S3 to serve the static content, while dynamic requests go through API Gateway to Lambda, which reads and writes data in DynamoDB, with CloudWatch used for monitoring.

![Extended architecture: CloudFront and S3 for static content, API Gateway, Lambda and DynamoDB for dynamic features, monitored with CloudWatch](/images/3-BlogPosted/bieu_do.png)

## Cost and cleanup

With no server running in the background, you pay nothing for compute. S3 charges mainly for storage, requests (`GET`, `PUT`) and data transferred out to the internet. For a portfolio of a few megabytes with few visitors, the cost is usually very small. See the current rates on the [Amazon S3 pricing page](https://aws.amazon.com/s3/pricing/).

Three habits worth keeping:

- Never put sensitive configuration files or secret keys in a public bucket.
- Set up cost alerts with **AWS Budgets**.
- When you finish experimenting, **Empty** and delete the buckets you no longer use.

## Conclusion

Not every website needs to start with a virtual server. For a static site, one S3 bucket, two HTML files and a bucket policy are enough to get you on the internet. When you need HTTPS, a custom domain or dynamic features, you can gradually expand from this same foundation.

## References

- [Hosting a static website using Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html)
- [Enabling website hosting](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EnableWebsiteHosting.html)
- [Setting permissions for website access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteAccessPermissionsReqd.html)
- [Blocking public access to your Amazon S3 storage](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)
- [Amazon S3 bucket naming rules](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucketnamingrules.html)
- [Restricting access to an Amazon S3 origin](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [Amazon S3 pricing](https://aws.amazon.com/s3/pricing/)