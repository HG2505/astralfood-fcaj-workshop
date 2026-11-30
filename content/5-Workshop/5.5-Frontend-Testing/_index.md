---
title: "Frontend Deploy & Testing"
date: 2026-12-07
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

#### 1. Build & Deploy React SPA to Amazon S3 + CloudFront

1. Configure `frontend/.env.production` pointing to your HTTPS Backend CloudFront URL:

```env
VITE_USE_MOCK=false
VITE_API_BASE_URL=https://d2mihrc22u6swg.cloudfront.net/api/v1
```

2. Build production assets, sync to the Frontend S3 bucket, and invalidate CloudFront cache:

```bash
cd frontend
npm install && npm run build
aws s3 sync dist/ s3://astralfood-frontend-<ACCOUNT_ID> --delete
aws cloudfront create-invalidation --distribution-id <FRONTEND_DIST_ID> --paths "/*"
```

3. **Enable SPA Routing (`403 / 404 → /index.html 200`):** In the Frontend CloudFront distribution under **Error pages**, map both HTTP `403` and `404` responses to **`/index.html`** with HTTP response code **`200`** so refreshing `/merchant` or `/admin` routes never triggers S3 Access Denied errors.

#### 2. Production API Testing & Validation

##### Test 1: Public Store Listing & Verified Ratings
```bash
curl -s https://d2mihrc22u6swg.cloudfront.net/api/v1/stores
```
*Expected:* HTTP `200`, returning active stores with persisted `category_tag`, true averaged `rating`, and `review_count` (`0` when unreviewed).

##### Test 2: Customer Reviews & Rating Distribution
```bash
curl -s https://d2mihrc22u6swg.cloudfront.net/api/v1/stores/<STORE_ID>/reviews
```
*Expected:* HTTP `200`, returning `average_rating`, `review_count`, `distribution` (`1–5` stars), and `reviews[]`.

##### Test 3: Live Gemini AI Menu Copilot
```bash
curl -s -X POST https://d2mihrc22u6swg.cloudfront.net/api/v1/ai/generate-description \
  -H "Content-Type: application/json" \
  -d '{"productName":"Bún Bò Huế Đặc Biệt","keywords":"cay nồng, bò tái, chả cua"}'
```
*Expected:* HTTP `200` with `"aiProvider": "gemini"`, `"aiModel": "gemini-flash-lite-latest"`, Vietnamese dish copy, 4 hashtags, and `suggestedPriceRange`.

##### Test 4: Negative RBAC Security Validation
```bash
curl -i https://d2mihrc22u6swg.cloudfront.net/api/v1/admin/stores
```
*Expected:* HTTP **`401 Unauthorized`** without an Admin JWT (or **`403 Forbidden`** when called with a `CUSTOMER` or `MERCHANT` token).

#### 3. Observability & Cost Verification (CloudWatch & Cost Explorer)

1. Inspect **Amazon CloudWatch → Log groups → `/aws/lambda/astralfood-order-processor`** to verify `ORDER_CREATED` / `ORDER_STATUS_UPDATED` processing, PDF uploads to S3 (`invoices/...pdf`), and zero SQS retry loops.
2. Check EC2 runtime logs via `pm2 logs astralfood-backend --lines 30`.
3. Audit **AWS Cost Explorer** service breakdown to confirm infrastructure spend stays within Free Tier / Credit limits.

#### 4. Live Production Demo & Video Proof

- **Live Production Frontend (CloudFront + S3):** [https://dl2uzojz50nh6.cloudfront.net](https://dl2uzojz50nh6.cloudfront.net)
- **Live Production Backend API (CloudFront + WAF + EC2):** [https://d2mihrc22u6swg.cloudfront.net/api/v1](https://d2mihrc22u6swg.cloudfront.net/api/v1)
- **End-to-End Video Demo (Customer → Merchant → Admin → S3 PDF & SES):** [AstralFood_Live_Demo_VuHuyDuc.mp4](https://huyduck2005.github.io/fcaj-internship-report/videos/AstralFood_Live_Demo_VuHuyDuc.mp4)
- **GitHub Source Repository:** [https://github.com/KiroYHR/astral-food](https://github.com/KiroYHR/astral-food)

![TypeScript Build, PM2 Online Status, and CloudFront HTTPS RBAC API Test](/images/5-Workshop/ec2-pm2-api-rbac-test.png)
*Figure 5.5a: Clean `npm run build` (`tsc`), PM2 `astralfood-backend` running `online` on EC2, and live CloudFront HTTPS RBAC verification.*

![Amazon CloudWatch Log Streams for Lambda astralfood-order-processor](/images/5-Workshop/cloudwatch-lambda-logs.jpg)
*Figure 5.5b: Amazon CloudWatch Log streams recorded for `astralfood-order-processor` during live Serverless invocations.*

![AstralFood Customer Portal Live on CloudFront](/images/5-Workshop/ui-customer-live.png)
*Figure 5.5c: Live Customer Portal on CloudFront (`dl2uzojz50nh6.cloudfront.net`) displaying categories, filters, and HCMC restaurants loaded from RDS.*

![AstralFood Merchant Hub Order Dispatch Kanban & S3 Invoice](/images/5-Workshop/ui-merchant-kanban-live.png)
*Figure 5.5d: Merchant Hub real-time Kanban dispatch board showing order statuses and direct S3 VAT PDF invoice download.*

![AstralFood System Admin Dashboard](/images/5-Workshop/ui-admin-dashboard-live.png)
*Figure 5.5e: System Admin Dashboard monitoring platform GMV, order completion rates, partner stores, and store approvals.*
