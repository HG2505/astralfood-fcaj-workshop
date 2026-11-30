---
title: "Architecture Overview"
date: 2026-12-07
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

#### 1. Real-World Problem & Workshop Goals

Building a multi-tenant food marketplace for independent restaurants requires solving four core engineering challenges simultaneously:
1. **Transactional integrity (ACID):** Pricing, voucher validation, and order creation must execute atomically in a relational database.
2. **Asynchronous decoupling:** Generating PDF invoices and sending transactional emails must never block the checkout API response.
3. **Strict 3-role RBAC & Multi-Tenant isolation:** Merchants must only manage their own stores, newly registered stores require Admin approval before adding dishes, and media uploads must bypass backend bandwidth bottlenecks.
4. **Cost-efficient Cloud operation:** Leverage AWS Free Tier (`t3.micro`, Single-AZ `db.t4g.micro`, CloudFront Free Plan + WAF, and pay-per-use SQS/Lambda).

#### 2. End-to-End AWS Architecture (`ap-southeast-1`)

![AstralFood AWS Architecture Overview](/images/5-Workshop/architecture-overview.png)
*Figure 5.1: Overall AstralFood AWS architecture spanning the S3/CloudFront React SPA, CloudFront + WAF API gateway, EC2 + RDS PostgreSQL, and SQS/Lambda/SES.*

#### 3. Service Selection & AWS Well-Architected Alignment

| AWS Service | Architectural Role | Justification |
| :--- | :--- | :--- |
| **Amazon CloudFront + AWS WAF** | Edge CDN, HTTPS & Firewall for Frontend & Backend | Low-latency edge caching in SEA, zero-cost HTTPS termination in front of EC2, and AWS WAF (`Core protections: Enabled - Monitor mode`, Free Plan `$0/month`) |
| **Amazon S3 (3 Buckets)** | Static SPA hosting (`frontend`), media (`media`), VAT PDFs (`invoices`) | Eleven-nines durability, isolated bucket policies, and direct browser uploads via Presigned PUT URLs |
| **Default VPC & EC2 (`t3.micro`)** | Default VPC with Security Groups (`astralfood-ec2-sg`, `astralfood-rds-sg`) & Node.js/Express API on Port `8000` (PM2) | Predictable Free-Tier compute with persistent connection pooling to RDS while avoiding ~$32/month NAT Gateway charges |
| **Amazon RDS PostgreSQL 18.3** | 7-table relational store (`db.t4g.micro`, Single-AZ, SSL) | Enforces ACID order transactions, real review aggregations, and Multi-Tenant foreign keys |
| **Amazon SQS + AWS Lambda** | Durable event queue & Serverless Worker (`Node.js 22.x`) | Buffers burst traffic and executes parallel PDF rendering + SES email dispatch via `Promise.allSettled` |
| **Amazon SES** | Transactional emails, Sandbox verification & Welcome Emails | Native AWS SDK v3 integration at minimal cost (~$0.10 per 1,000 emails) |
| **AWS IAM & CloudWatch** | Least-Privilege access control & centralized observability | Scoped team credentials and real-time Lambda / SQS troubleshooting |

#### 4. Primary Data Flows

1. **Order & Serverless Fulfillment Flow:** `Customer (React)` → `CloudFront + WAF` → `EC2 API` → `RDS PostgreSQL (ACID)` → `SQS` → `Lambda order-processor` → parallel `{S3 Invoices PDF, SES Email}`.
2. **AI Copilot & S3 Media Flow:** `Merchant` → `AI Copilot (Gemini v1beta cascade / Fallback)` → `POST /media/presigned-url` → browser `PUT` directly to `S3 Media` → save metadata in `RDS`.

#### 5. AWS Well-Architected Framework Alignment (5 Pillars + Sustainability)

| Well-Architected Pillar | Current Production Implementation | Production Upgrade Roadmap |
| :--- | :--- | :--- |
| **Operational Excellence** | Feature-branch Git workflow (`feat/*` → Pull Request → `main`), PM2 + `systemd` auto-restart for Backend on EC2, and **Amazon CloudWatch Logs** streaming real-time execution logs for `astralfood-order-processor`. | Automate CI/CD via GitHub Actions & IaC (Terraform/CDK); configure 14-day CloudWatch log retention. |
| **Security** | **IAM Least Privilege** groups (`AstralFood-Frontend-Group`, `AstralFood-Serverless-Group`) plus scoped Lambda Execution Role; **AWS WAF** (`Core protections: Enabled - Monitor mode`) on Backend CloudFront; Security Group `astralfood-rds-sg` isolating port `5432`; mandatory SSL (`sslmode=require`) to RDS; `bcrypt` + JWT + 3-role RBAC + `assertStoreOwnership` multi-tenant checks. | Move RDS/EC2 into Private Subnets behind ALB + ACM; enforce `X-Origin-Verify` shared header between CloudFront and Express. |
| **Reliability** | **ACID Transactions** on RDS PostgreSQL; **Amazon SQS** (`astralfood-orders-queue`) buffering order events; Lambda `Promise.allSettled` + `ReportBatchItemFailures` (`BatchSize = 10`) isolating SES Sandbox `MessageRejected` errors so PDF creation never fails; Gemini AI **Model Cascade + Smart Fallback**. | Attach **SQS Dead-Letter Queue (`astralfood-orders-dlq`, `maxReceiveCount = 3`)**, set `VisibilityTimeout = 180s`, and enable RDS Multi-AZ. |
| **Performance Efficiency** | **Amazon CloudFront CDN** serving the React SPA with low latency in Vietnam; **S3 Presigned PUT URLs** (300s TTL) offloading image uploads from EC2; decoupling PDF/Email generation from checkout HTTP latency. | Upgrade order polling to WebSocket / AppSync and add ElastiCache (Redis) for high-concurrency reads. |
| **Cost Optimization** | Maximizes **AWS Free Tier** (`t3.micro`, Single-AZ `db.t4g.micro`), **CloudFront Free Plan + WAF (`$0/month`)** instead of ALB (~`$18.40/month`), Default VPC avoiding NAT Gateway (~`$32/month`), and pay-per-use Lambda + SQS. | Enable S3 Lifecycle Policies (90-day Standard-IA / 365-day Glacier) and configure AWS Budgets alerts (`$5` / `$10`). |
| **Sustainability** *(Checklist)* | Uses **AWS Graviton ARM** (`db.t4g.micro`) for energy efficiency, consolidates two workers into a single lightweight Lambda using `pdfkit` (`~6.5 KB/PDF`, no heavy Chromium/Puppeteer), and caches static assets at CloudFront edge locations. | Schedule automated off-hours shutdown for non-production environments. |

#### 6. Cost Estimation & Cost Optimization (AWS Pricing Calculator — `ap-southeast-1`)

Estimated monthly cost via **AWS Pricing Calculator** in **Asia Pacific (Singapore — `ap-southeast-1`)** for pilot production & demo load (~10,000 visits and ~1,000 orders/month):

| No. | AWS Service | Specification | Free Tier / Actual (USD/month) | Post-Free-Tier Estimate (USD/month) |
| :-: | :--- | :--- | :---: | :---: |
| 1 | **Amazon EC2** | 1x `t3.micro` (Linux, 730 hrs/month, 20 GB EBS gp3) | **$0.00** *(12-month Free Tier)* | ~$9.50 |
| 2 | **Amazon RDS (PostgreSQL)** | 1x `db.t4g.micro`, Single-AZ, 20 GB gp2 storage | **$0.00** *(12-month Free Tier)* | ~$14.20 |
| 3 | **Amazon S3 (3 Buckets)** | ~1 GB media/invoices/build; ~20,000 GET, ~2,000 PUT | **$0.00** *(5 GB Free Tier)* | ~$0.15 |
| 4 | **Amazon CloudFront + WAF** | 2 distributions (Frontend & Backend), Free Plan (`$0`), < 10 GB egress | **$0.00** *(Free Plan / 1 TB Free Tier)* | **$0.00** *(Free Plan)* |
| 5 | **Amazon SQS** | Standard Queue `astralfood-orders-queue`, ~5,000 requests/month | **$0.00** *(1M free req/month)* | **$0.00** |
| 6 | **AWS Lambda** | `astralfood-order-processor` (`Node.js 22.x`, 256 MB RAM, ~2,000 invocations) | **$0.00** *(1M free req/month)* | **$0.00** |
| 7 | **Amazon SES** | ~2,000 transactional emails/month | **~$0.00 – $0.20** | ~$0.20 |
| 8 | **Amazon CloudWatch** | Basic metrics + ~0.5 GB Lambda logs/month | **$0.00** *(5 GB Free Tier)* | ~$0.25 |
| | **Total** | **Total Estimated Infrastructure Spend** | **~$0.00 – $0.20 / month** (~$2.40 / year) | **~$24.30 / month** |

##### 4 Applied Cost Optimization Practices
1. **CloudFront Free Plan + WAF instead of ALB:** Terminates HTTPS in front of EC2 via CloudFront Custom Origin at `$0` fixed monthly cost instead of provisioning an ALB (~`$18.40/month` plus custom domain/ACM overhead).
2. **Default VPC + Single-AZ instead of Multi-AZ & NAT Gateway:** Eliminates ~`$32/month` fixed NAT Gateway charges while keeping RDS inside the `db.t4g.micro` Free Tier.
3. **Pay-per-use Serverless & Direct S3 Presigned Uploads:** Moves PDF/Email work to Lambda + SQS (billed only per invocation) and offloads media transfers straight from the browser to S3.
4. **Proactive Spend Governance:** Monitors per-service usage in **AWS Cost Explorer** and enforces complete teardown steps in [Section 5.6 Clean-up](../5.6-cleanup/).
