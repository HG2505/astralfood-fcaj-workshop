---
title: "Serverless SQS, Lambda, SES & AI"
date: 2026-12-07
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

#### 1. Provision Amazon SQS Queue

Create a **Standard Queue** named `astralfood-orders-queue` in `ap-southeast-1`:

```bash
aws sqs create-queue --queue-name astralfood-orders-queue --region ap-southeast-1
```

Upon order checkout (`POST /api/v1/orders`) or status transition (`PATCH /api/v1/orders/:id/status`), the Backend dispatches `sendOrderEventToSQS()` asynchronously without blocking the HTTP response.

#### 2. Deploy AWS Lambda `astralfood-order-processor` (`Node.js 22.x`)

1. Create an Execution Role granting SQS consume permissions, CloudWatch Logs writes, S3 object puts on `astralfood-invoices-*`, and `ses:SendEmail`.
2. Deploy `astralfood-order-processor` on **Node.js 22.x** and attach an **SQS Event Source Mapping** to `astralfood-orders-queue` (Batch size = `5`).
3. **Fault Isolation Pattern:** Under **AWS SES Sandbox**, sending to unverified recipients throws `MessageRejected`. To prevent email rejections from aborting PDF generation or causing infinite SQS retries, the Lambda executes both branches concurrently via **`Promise.allSettled`** and safely absorbs SES rejections:

```javascript
const [invoiceResult, emailResult] = await Promise.allSettled([
  isCompleted ? generateAndUploadPdfInvoice(event) : Promise.resolve(null),
  sendStatusEmailViaSES(event),
]);

if (emailResult.status === 'rejected') {
  console.warn('[SES SANDBOX WARN]', emailResult.reason?.message);
}
if (invoiceResult.status === 'rejected') {
  throw invoiceResult.reason; // Only retry on real PDF/S3 failures
}
```

Package and deploy from `lambda-workers/order-processor`:

```powershell
cd lambda-workers/order-processor
npm install --omit=dev
.\deploy-aws.ps1
```

#### 3. Amazon SES Auto-Verification & Automated Welcome Email

1. Verify your sender identity (`SENDER_EMAIL`) in **Amazon SES → Verified identities**.
2. On user registration (`POST /api/v1/auth/register`), the Backend triggers `VerifyEmailIdentityCommand` automatically.
3. Once verified (`?notifyWelcome=true`), the Backend dispatches a single deduplicated **AstralFood Welcome Email** backed by `welcomeEmailSentCache`.

#### 4. Google Gemini AI Copilot (`v1beta` Cascade + Fallback)

In `backend/src/services/aiService.ts`, instead of locking onto a single model prone to deprecation (`404`) or transient spikes (`503`), the service calls the `v1beta` REST endpoint with `X-goog-api-key` and a `10s` timeout across a **Model Cascade**:
1. `process.env.GEMINI_MODEL` (optional override)
2. `gemini-flash-lite-latest` *(fast primary responder ~1.2s)*
3. `gemini-flash-latest`
4. `gemini-3.8-flash`
5. Vietnamese dish-aware `buildSmartFallback()` ensuring zero user-facing downtime during demos.

![Serverless Order Processing Pipeline: SQS, Lambda, S3 PDF, and SES](/images/5-Workshop/lambda-sqs-ses-architecture.jpg)
*Figure 5.4a: Asynchronous Serverless post-order pipeline on AWS (`ap-southeast-1`): `EC2` → `Amazon SQS` → `AWS Lambda (astralfood-order-processor)` → parallel `S3` PDF invoice storage and `Amazon SES` email notifications monitored via `CloudWatch`.*

![AWS Lambda astralfood-order-processor with SQS Trigger on AWS Console](/images/5-Workshop/lambda-sqs-trigger-console.jpg)
*Figure 5.4b: AWS Lambda Console showing `astralfood-order-processor` wired to the `SQS` trigger along with `notificationService.js` handler source.*
