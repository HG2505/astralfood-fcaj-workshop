---
title: "Blog 3"
date: 2026-11-30
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# AMAZON SQS + AWS LAMBDA + SES SANDBOX: 3 REAL-WORLD PITFALLS IN A SERVERLESS POST-ORDER PIPELINE AND HOW TO FIX THEM

> **Author:** Vũ Huy Đức (Huy Đứck)  
> **Original Post on AWS Study Group VN:** https://www.facebook.com/groups/awsstudygroupfcj/posts/2353307685434190/

Hi everyone, I recently implemented an asynchronous post-order processing pipeline on AWS (`ap-southeast-1`) handling two tasks right after checkout: generating a PDF invoice stored in **Amazon S3** and sending a confirmation email via **Amazon SES**. Everything passed 100% in local unit tests, yet once deployed to AWS and inspected in CloudWatch Logs, **3 subtle pitfalls** surfaced immediately. Here is a concise summary to help fellow Serverless builders save debugging time.

![Serverless Post-Order Processing Flow on AWS: SQS, Lambda, S3, and SES](/images/3-BlogsPosted/blog3-sqs-lambda-s3-ses.jpg)

## 1. Attaching 2 Lambdas to 1 SQS Queue → Missing PDFs on Some Orders, Missing Emails on Others

Initially, I split the logic into two separate Lambda functions (one for PDF generation, one for email dispatch) and wired both triggers to the same **Amazon SQS** queue.

- **Root cause:** Amazon SQS follows the **Competing Consumers** pattern — each message is delivered to only **one consumer** at a time, rather than broadcasting copies like Amazon SNS.
- **Solution:** Consolidated into a **single unified Lambda function** (`Node.js 22.x`, `256 MB RAM`, `30s Timeout`) running both branches concurrently via `Promise.allSettled`, while enabling **`ReportBatchItemFailures`** on the SQS Trigger (`BatchSize = 10`) so transient network errors only retry the exact failed message instead of replaying the whole batch.

## 2. Infinite Retry Loop When Amazon SES Sandbox Throws MessageRejected

In internship/dev environments, Amazon SES **Sandbox** mode only delivers emails to pre-verified addresses. Whenever a test order uses an unverified address (e.g., `customer@gmail.com`), SES rejects the call immediately with `MessageRejected`.

- **Impact:** Returning every error in `batchItemFailures` causes SQS to repeatedly re-deliver the same message once Visibility Timeout expires, creating an **infinite retry loop** that floods CloudWatch Logs and wastes invocations.
- **Solution:** Separate transient failures (`throttling`, `timeout` → retryable) from permanent SES Sandbox errors (`MessageRejected` → emit a `WARN [SES][SKIPPED]` log for auditing and return an empty `batchItemFailures` array to stop the retry loop immediately).

## 3. Generating a Lightweight 6.5 KB Watermarked PDF in Lambda & Safely Fixing S3 403 Forbidden

Instead of bundling Chromium/Puppeteer weighing hundreds of MBs and hurting cold starts, I used pure Node.js **PDFKit** to draw an A4 invoice with a watermark directly in memory. Real execution time for both PDF generation and email sending measured on CloudWatch was roughly **1.1 seconds/order**, with each PDF weighing just **6.5 KB**.

- **`403` error when opening the PDF link:** Even after Lambda successfully uploaded the file to S3, downloads were blocked because S3 enables **Block Public Access** by default.
- **Safe solution:** Never open the entire bucket or ACLs to the public. Keep both **Block ACLs** toggles locked 100% and attach a scoped **Bucket Policy** granting `s3:GetObject` strictly on the `invoices/*` prefix so invoice URLs return `HTTP 200 OK` while all other paths stay protected with `403`.

## 4. Free Tier Scope and Production Hardening Notes

- **IAM Least Privilege:** Create a dedicated Lambda Execution Role granting only read/delete permissions on the exact SQS queue ARN, `s3:PutObject` on `invoices/*`, and `ses:SendEmail`.
- **Reference cost:** At **5,000 orders/month**, Lambda, SQS, and CloudWatch fit comfortably inside the **AWS Free Tier** (estimated total cost around **$0.05 – $0.55 USD/month**).
- **Recommended upgrades before moving to Production:**
  - Set SQS **`VisibilityTimeout` to at least 6× Lambda Timeout** (`180s` for a `30s` function).
  - Attach a **Dead-Letter Queue (DLQ)** (`maxReceiveCount = 3`) to isolate poison messages.
  - Request exit from **SES Sandbox** along with domain **DKIM/SPF** verification.
  - Switch to **S3 Presigned GET URLs** if invoices contain sensitive customer data.
  - Enable **S3 Lifecycle Policies** (`90 days Standard-IA`, `365 days Glacier IR`) and **CloudWatch Alarms**.

## References

- [Reporting batch item failures for Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html)
- [Configuring an Amazon SQS queue to trigger AWS Lambda (Visibility Timeout & DLQ)](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-configure-lambda-function-trigger.html)
- [Blocking public access & S3 Bucket Policies](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)
- [Moving out of the Amazon SES sandbox](https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html)

`#AWS` `#AWSStudyGroup` `#FCAJ` `#FirstCloudJourney` `#Serverless` `#AmazonSQS` `#AWSLambda` `#AmazonS3` `#AmazonSES`
