---
title: "Resource Clean-up"
date: 2026-12-07
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

Once testing and project evaluation are complete, follow these steps in order to cleanly decommission all AWS resources and avoid unintended ongoing billing after the 12-month Free Tier window:

#### 1. Disable and Delete Amazon CloudFront & AWS WAF
1. Open **Amazon CloudFront → Distributions** for both Frontend and Backend (`astralfood-backend-cdn`).
2. Select each distribution → click **Disable** → wait until status becomes **Disabled**, then click **Delete**.
3. Open **AWS WAF & Shield → Web ACLs** (Global/CloudFront scope) and delete any attached Web ACLs.

#### 2. Empty and Delete the Three Amazon S3 Buckets
S3 requires buckets to be empty before deletion. Remove all objects and buckets via CLI:

```bash
aws s3 rb s3://astralfood-frontend-<ACCOUNT_ID> --force
aws s3 rb s3://astralfood-media-<ACCOUNT_ID> --force
aws s3 rb s3://astralfood-invoices-<ACCOUNT_ID> --force
```

#### 3. Delete AWS Lambda, SQS Queue & CloudWatch Log Groups
1. Open **AWS Lambda → Functions → `astralfood-order-processor`**: remove the SQS Event Source Mapping, then click **Actions → Delete function**.
2. Delete the SQS queue:
   ```bash
   aws sqs delete-queue --queue-url https://sqs.ap-southeast-1.amazonaws.com/<ACCOUNT_ID>/astralfood-orders-queue
   ```
3. Open **CloudWatch → Log groups** and delete `/aws/lambda/astralfood-order-processor` to eliminate log retention fees.

#### 4. Terminate Amazon EC2, Delete Amazon RDS & Remove Security Groups
1. **Amazon EC2:** Select `astralfood-backend-ec2` → **Instance state → Terminate instance** (verify attached EBS volume is deleted on termination).
2. **Amazon RDS:** Select `astralfood-db` → **Actions → Delete** (uncheck final snapshot creation for lab environments to avoid ongoing snapshot storage charges).
3. **VPC Security Groups:** Once EC2 and RDS termination completes, delete `astralfood-rds-sg` first, followed by `astralfood-ec2-sg`.

#### 5. Clean Up Amazon SES Identities & AWS IAM Users/Groups
- Remove project-specific IAM Access Keys, IAM Users, and IAM Groups in the **IAM Console**.
- Revisit **AWS Billing and Cost Management → Cost Explorer** 24 hours later to confirm zero active charges remain.
