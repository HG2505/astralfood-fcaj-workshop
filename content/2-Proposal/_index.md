---
title: "Proposal"
date: 2026-10-09
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# AstralFood — AI-Powered Omnichannel Food Ordering Platform on AWS

### 1. Executive Summary

**AstralFood** is a **Multi-Tenant Food Ordering & E-Commerce Platform** serving three distinct user portals: **Customer (`CUSTOMER`)**, **Merchant (`MERCHANT`)**, and **System Admin (`ADMIN`)**. Built and operated on **Amazon Web Services (`ap-southeast-1`, Singapore)**, the platform combines a TypeScript/Express REST API core (**Amazon EC2 + Amazon RDS PostgreSQL**) with an asynchronous **Serverless fulfillment pipeline (Amazon SQS → AWS Lambda → Amazon S3 PDF & Amazon SES)** and **Google Gemini AI Menu Copilot**.

- **Production Frontend (CloudFront + S3):** `https://dl2uzojz50nh6.cloudfront.net`
- **Production Backend API (CloudFront + AWS WAF + EC2):** `https://d2mihrc22u6swg.cloudfront.net/api/v1`
- **End-to-End Live Video Demo:** `https://huyduck2005.github.io/fcaj-internship-report/videos/AstralFood_Live_Demo_VuHuyDuc.mp4`
- **Project Source Code (GitHub):** `https://github.com/KiroYHR/astral-food`

---

### 2. Problem Statement

#### Current Challenges
1. **High intermediary commissions:** Independent restaurants often lose 20%–30% per order to traditional aggregators while lacking dedicated analytics and menu control.
2. **Manual, error-prone catalog operations:** Drafting appealing dish descriptions, organizing food categories, toggling out-of-stock status, and reconciling invoices manually consume excessive staff effort.
3. **Synchronous API bottlenecks:** Performing database transactions, PDF invoice rendering, and SMTP/SES email delivery synchronously inside the checkout request degrades response times and risks timeouts under traffic spikes.
4. **Multi-Tenant security & media bloat risks:** Without strict ownership guards, store approval gates, and direct cloud media uploads, platforms risk cross-store data leaks, spam listings, and `413 Payload Too Large` bottlenecks.

#### Solution Overview
- Decouple ACID order checkout (**Amazon RDS PostgreSQL**) from asynchronous document and email workflows (**Amazon SQS + AWS Lambda**) for fast API responses.
- Offload SPA hosting and image transfers to **Amazon S3 + Amazon CloudFront CDN** using time-limited **S3 Presigned PUT URLs**.
- Embed **Google Gemini AI (`v1beta` model cascade + Vietnamese smart fallback)** so merchants can generate SEO-ready dish copy, tags, and price suggestions instantly.

---

### 3. Proposed Solution & AWS Architecture

#### Architecture Diagram
![AstralFood Multi-Tenant Architecture on AWS](/images/2-Proposal/astralfood-aws-architecture.png)
*Figure 1: Three-tier AWS architecture for AstralFood (`ap-southeast-1`) combining S3 + CloudFront + WAF, EC2 + RDS PostgreSQL, and asynchronous SQS + Lambda + SES processing.*

#### 11 AWS Services Deployed in Production

| Category | AWS Service | Production Role in AstralFood |
| :--- | :--- | :--- |
| **Compute** | **Amazon EC2** | `t3.micro` (Ubuntu Linux) running Node.js/Express TypeScript API on port `8000` via PM2 + systemd |
| **Compute (Serverless)** | **AWS Lambda** | `astralfood-order-processor` (`Node.js 22.x`, 256 MB, 30s timeout) consuming SQS (`BatchSize = 10`, `ReportBatchItemFailures`) with `Promise.allSettled` |
| **Database** | **Amazon RDS** | PostgreSQL 18.3 (`db.t4g.micro`, Single-AZ, SSL `sslmode=require`) storing 7 normalized tables |
| **Storage** | **Amazon S3 (3 Buckets)** | `astralfood-frontend-*` (SPA), `astralfood-media-*` (Catalog/Store images + CORS), `astralfood-invoices-*` (PDF VAT invoices) |
| **Networking & CDN** | **Amazon VPC & CloudFront** | Default VPC with Security Groups (`astralfood-ec2-sg`, `astralfood-rds-sg`, SSL `sslmode=require`); two CloudFront distributions serving HTTPS for Frontend & Backend |
| **Security** | **AWS IAM & AWS WAF** | Least-Privilege IAM Groups (`Frontend-Group`, `Serverless-Group`) & AWS WAF (`Core protections: Enabled - Monitor mode`, CloudFront Free Plan `$0/month`) |
| **Integration & Email** | **Amazon SQS & Amazon SES** | `astralfood-orders-queue` decoupling order events; SES for sandbox email verification, welcome emails & order alerts |
| **Observability** | **Amazon CloudWatch** | Capturing Lambda execution logs, SES sandbox diagnostics, and production operational metrics |

#### Alignment with AWS Well-Architected Framework
- **Operational Excellence:** Feature-branch Git workflow with PR reviews, PM2 process auto-restart on EC2, and centralized CloudWatch logging for Serverless workers.
- **Security:** Scoped IAM roles/groups (Least Privilege), Security Group isolation on RDS port `5432`, `bcrypt` + JWT + 3-role RBAC enforcement, `assertStoreOwnership` multi-tenant checks, and strict `.gitignore` secret hygiene.
- **Reliability:** ACID database transactions on RDS, durable SQS buffering, `Promise.allSettled` fault isolation in Lambda (preventing SES Sandbox `MessageRejected` errors from blocking PDF generation), and multi-model AI fallback.
- **Performance Efficiency:** CloudFront edge caching for static assets and HTTPS routing, plus direct browser-to-S3 Presigned PUT uploads.
- **Cost Optimization:** Engineered around AWS Free Tier (`t3.micro`, Single-AZ `db.t4g.micro`, CloudFront Free Plan + WAF, pay-per-use Lambda/SQS).

---

### 4. End-to-End Workflows

1. **Order Placement & Serverless Fulfillment Workflow:**
   Customer browses stores and categorized menus on React SPA (`CloudFront + S3`) → submits `POST /api/v1/orders` with JWT through `CloudFront + WAF` to `EC2` → Backend validates product prices and `FREESHIP` voucher in an **ACID Transaction** on `RDS PostgreSQL` → dispatches `ORDER_CREATED` to `Amazon SQS` and immediately returns HTTP `201` → `AWS Lambda` consumes the event and sends confirmation via `Amazon SES`. When the Merchant marks an order `COMPLETED`, SQS triggers Lambda to generate a **PDF invoice** (`pdfkit`) uploaded to `S3 Invoices` alongside a completion email; the Customer can then submit a **1–5 star review** (`POST /api/v1/orders/:id/review`), recalculating real `Store.rating` averages in RDS.
2. **Merchant Onboarding, Admin Approval & AI/S3 Catalog Workflow:**
   User registers (`POST /api/v1/auth/register`) → Backend triggers `AWS SES` identity verification and sends a one-time Welcome Email upon confirmation → Merchant submits store profile with food category tag (`isActive = false`) → Admin reviews and approves or rejects (`PATCH /admin/stores/:id/status` or `DELETE /admin/stores/:id/reject`) → Once approved, Merchant uses **AI Menu Copilot** (`POST /api/v1/ai/generate-description`) for Vietnamese SEO descriptions/tags/pricing, fetches an **S3 Presigned URL** (`POST /api/v1/media/presigned-url`) to upload dish photos directly to `S3 Media`, and publishes the menu.

---

### 5. Technical Implementation & 12-Week Roadmap

- **Phase 1 (Weeks 1–3 | 21/09 – 09/10/2026):** AWS foundations, project scoping, Cloud Architecture, 7-table ERD, UML diagrams, and REST API Contract.
- **Phase 2 (Weeks 4–6 | 12/10 – 30/10/2026):** Provision IAM, RDS, EC2 + PM2, S3, SQS; build 20 Backend Core APIs, `serializer.ts`, and `seed.ts` (6 HCMC stores, 25 dishes, 31 S3 images).
- **Phase 3 (Weeks 7–9 | 02/11 – 20/11/2026):** Configure CloudFront + WAF HTTPS, real JWT/bcrypt RBAC, Lambda `order-processor`, SES Auto-Verify, Multi-Tenant isolation, and Admin approval gates.
- **Phase 4 (Weeks 10–12 | 23/11 – 18/12/2026):** Live Chrome QA, real Store Review/Rating system, category CRUD, Admin list menu moderation, Gemini `v1beta` cascade fix, End-to-End testing, and Workshop submission.

---

### 6. Cost Estimation & Optimization

Estimated monthly cost via **AWS Pricing Calculator** in **Asia Pacific (Singapore — `ap-southeast-1`)** for pilot production traffic (~10,000 visits and ~1,000 orders/month):

| No. | AWS Service | Specification | Free Tier / Actual (USD/month) | Post-Free-Tier Estimate (USD/month) |
| :-: | :--- | :--- | :---: | :---: |
| 1 | **Amazon EC2** | 1x `t3.micro` (Linux, 730 hrs/month, 20 GB EBS gp3) | **$0.00** *(12-month Free Tier)* | ~$9.50 |
| 2 | **Amazon RDS (PostgreSQL)** | 1x `db.t4g.micro`, Single-AZ, 20 GB gp2 storage | **$0.00** *(12-month Free Tier)* | ~$14.20 |
| 3 | **Amazon S3 (3 Buckets)** | ~1 GB media/invoices/build; ~20,000 GET, ~2,000 PUT | **$0.00** *(5 GB Free Tier)* | ~$0.15 |
| 4 | **Amazon CloudFront + WAF** | 2 distributions (Frontend & Backend), Free Plan (`$0`), < 10 GB egress | **$0.00** *(Free Plan / 1 TB Free Tier)* | **$0.00** *(Free Plan)* |
| 5 | **Amazon SQS** | Standard Queue, ~5,000 requests/month | **$0.00** *(1M free req/month)* | **$0.00** |
| 6 | **AWS Lambda** | `Node.js 22.x`, 256 MB RAM, ~2,000 invocations/month (~500ms) | **$0.00** *(1M free req/month)* | **$0.00** |
| 7 | **Amazon SES** | ~2,000 transactional emails/month from EC2/Lambda | **~$0.00 – $0.20** | ~$0.20 |
| 8 | **Amazon CloudWatch** | Basic metrics + ~0.5 GB Lambda logs/month | **$0.00** *(5 GB Free Tier)* | ~$0.25 |
| | **Total** | **Total Estimated Infrastructure Spend** | **~$0.00 – $0.20 / month** (~$2.40 / 12 months) | **~$24.30 / month** |

#### Cost Optimization Practices
1. Deployed Single-AZ `db.t4g.micro` and `t3.micro` for the MVP phase while avoiding idle NAT Gateways (~$32/month savings).
2. Used **CloudFront Free Plan + WAF** to terminate HTTPS for both S3 and EC2 at zero incremental CDN cost.
3. Offloaded media transfers via **S3 Presigned URLs** and asynchronous order processing via **Lambda + SQS** pay-per-use.

---

### 7. Risk Assessment & Mitigation

| Risk | Likelihood | Impact | Mitigation Applied |
| :--- | :---: | :---: | :--- |
| **AWS SES Sandbox rejects unverified emails (`MessageRejected`)** | High | Medium | Auto-verify emails upon registration and isolate SES errors in Lambda via `Promise.allSettled` so SQS never dead-loops and PDF creation succeeds |
| **External Gemini AI deprecation or overload (`403`/`404`/`503`)** | Medium | Low | Implemented `v1beta` REST **Model Cascade** (`gemini-flash-lite-latest` → `gemini-flash-latest`) plus Vietnamese smart fallback |
| **Credential leakage or unexpected cloud billing** | Low | High | Scoped IAM *Least Privilege*, strict `.gitignore`, zero hardcoded secrets, and active AWS Cost Explorer / Billing monitoring |
| **Cross-tenant data access or spam store listings** | Low | High | Enforced JWT RBAC, `assertStoreOwnership`, and Admin store approval gates before enabling menu edits |

---

### 8. Expected Outcomes & Future Roadmap

- **Achieved Outcomes:** AstralFood operates live across Production CloudFront endpoints with full 3-role workflows, ACID transactions, automated S3 PDF invoices, SES notifications, verified store ratings, and live Gemini AI assistance.
- **Future Enhancements:** Add online payment gateways (VNPay/MoMo webhooks), a dedicated Delivery Driver portal, dynamic campaign vouchers, **SES Production Access**, **WebSocket** real-time order updates, **GitHub Actions CI/CD**, and **AWS Secrets Manager + ElastiCache (Redis)**.
