---
title: "Prerequisites & S3 Setup"
date: 2026-12-07
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

#### 1. Prerequisites & Required Tools

- An AWS Account (recommended Region: **Asia Pacific (Singapore) — `ap-southeast-1`**).
- Local tooling: **Node.js >= 20**, **Git**, **AWS CLI v2**, and **Docker Desktop** (optional for local PostgreSQL).
- A **Google AI Studio** API key (`GEMINI_API_KEY`) for AI Menu Copilot.

> **Security Warning:** Never hardcode AWS Access Keys, RDS passwords, `JWT_SECRET`, or `GEMINI_API_KEY` into source files or Git repositories. Store all secrets in `.env` files ignored by `.gitignore`.

#### 2. Configure AWS IAM Using Least Privilege

1. Open **AWS Management Console → IAM → Account Alias** and configure a readable team sign-in alias.
2. Create role-scoped IAM Groups instead of granting `AdministratorAccess` broadly:
   - `AstralFood-Frontend-Group`: `AmazonS3FullAccess` (or scoped frontend bucket policy) + `CloudFrontFullAccess`.
   - `AstralFood-Serverless-Group`: `AmazonSQSFullAccess` + `AWSLambda_FullAccess` + `CloudWatchLogsFullAccess`.
3. Attach a scoped IAM Policy for the Backend service user covering only the project S3 prefixes, SQS queue, and SES actions:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ScopedMediaAndInvoicesAccess",
      "Effect": "Allow",
      "Action": ["s3:PutObject", "s3:GetObject", "s3:DeleteObject"],
      "Resource": [
        "arn:aws:s3:::astralfood-media-<ACCOUNT_ID>/*",
        "arn:aws:s3:::astralfood-invoices-<ACCOUNT_ID>/*"
      ]
    },
    {
      "Sid": "ScopedSQSAndSES",
      "Effect": "Allow",
      "Action": [
        "sqs:SendMessage",
        "ses:VerifyEmailIdentity",
        "ses:GetIdentityVerificationAttributes",
        "ses:SendEmail"
      ],
      "Resource": "*"
    }
  ]
}
```

#### 3. Create the Three Amazon S3 Buckets

Create the three buckets in `ap-southeast-1`:

```bash
aws s3 mb s3://astralfood-media-<ACCOUNT_ID> --region ap-southeast-1
aws s3 mb s3://astralfood-invoices-<ACCOUNT_ID> --region ap-southeast-1
aws s3 mb s3://astralfood-frontend-<ACCOUNT_ID> --region ap-southeast-1
```

##### Step 3.1: Configure CORS for Media Bucket (`astralfood-media-<ACCOUNT_ID>`)
Allow the React frontend to upload images directly using **S3 Presigned PUT URLs**:

```json
[
  {
    "AllowedHeaders": ["*"],
    "AllowedMethods": ["GET", "PUT", "HEAD"],
    "AllowedOrigins": [
      "https://dl2uzojz50nh6.cloudfront.net",
      "http://localhost:5173"
    ],
    "ExposeHeaders": ["ETag"],
    "MaxAgeSeconds": 3000
  }
]
```

Apply the CORS policy via CLI:

```bash
aws s3api put-bucket-cors --bucket astralfood-media-<ACCOUNT_ID> --cors-configuration file://cors.json
```

##### Step 3.2: Scope Public Read Policy to `invoices/*` (`astralfood-invoices-<ACCOUNT_ID>`)
Permit public `s3:GetObject` solely under `invoices/*` so customers can open their VAT PDF receipts securely:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadInvoicesOnly",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::astralfood-invoices-<ACCOUNT_ID>/invoices/*"
    }
  ]
}
```

![Amazon S3 Buckets for AstralFood in ap-southeast-1](/images/5-Workshop/s3-buckets-console.jpg)
*Figure 5.2a: Amazon S3 Console (`ap-southeast-1`) displaying the `astralfood-frontend-*`, `astralfood-invoices-*`, and `astralfood-media-*` buckets.*

![AWS IAM Group Policies Setup](/images/5-Workshop/iam-policies-setup.png)
*Figure 5.2b: Scoped AWS Managed Policies attached to team IAM Groups on the AWS IAM Console.*

![Direct-to-S3 Upload Flow via Presigned URL and CORS](/images/5-Workshop/s3-presigned-url-flow.jpg)
*Figure 5.2c: Direct-to-S3 upload flow using JWT-authorized Presigned PUT URLs, CORS rules, and matching Content-Type headers.*
