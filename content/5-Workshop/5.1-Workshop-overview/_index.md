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

![AstralFood AWS Architecture Overview](/images/5-Workshop/architecture-overview.jpg)
*Figure 5.1: Overall AstralFood AWS architecture spanning the S3/CloudFront React SPA, CloudFront + WAF API gateway, EC2 + RDS PostgreSQL, and SQS/Lambda/SES.*

#### 3. Service Selection & AWS Well-Architected Alignment

| AWS Service | Architectural Role | Justification |
| :--- | :--- | :--- |
| **Amazon CloudFront + AWS WAF** | Edge CDN, HTTPS & Firewall for Frontend & Backend | Low-latency edge caching in SEA, zero-cost HTTPS termination in front of EC2, and edge WAF filtering |
| **Amazon S3 (3 Buckets)** | Static SPA hosting (`frontend`), media (`media`), VAT PDFs (`invoices`) | Eleven-nines durability, isolated bucket policies, and direct browser uploads via Presigned PUT URLs |
| **Amazon VPC & EC2 (`t3.micro`)** | Network isolation & Node.js/Express API on Port `8000` (PM2) | Predictable Free-Tier compute with persistent connection pooling to RDS |
| **Amazon RDS PostgreSQL 18.3** | 7-table relational store (`db.t4g.micro`, Single-AZ, SSL) | Enforces ACID order transactions, real review aggregations, and Multi-Tenant foreign keys |
| **Amazon SQS + AWS Lambda** | Durable event queue & Serverless Worker (`Node.js 22.x`) | Buffers burst traffic and executes parallel PDF rendering + SES email dispatch via `Promise.allSettled` |
| **Amazon SES** | Transactional emails, Sandbox verification & Welcome Emails | Native AWS SDK v3 integration at minimal cost (~$0.10 per 1,000 emails) |
| **AWS IAM & CloudWatch** | Least-Privilege access control & centralized observability | Scoped team credentials and real-time Lambda / SQS troubleshooting |

#### 4. Primary Data Flows

1. **Order & Serverless Fulfillment Flow:** `Customer (React)` → `CloudFront + WAF` → `EC2 API` → `RDS PostgreSQL (ACID)` → `SQS` → `Lambda order-processor` → parallel `{S3 Invoices PDF, SES Email}`.
2. **AI Copilot & S3 Media Flow:** `Merchant` → `AI Copilot (Gemini v1beta cascade / Fallback)` → `POST /media/presigned-url` → browser `PUT` directly to `S3 Media` → save metadata in `RDS`.
