---
title: "Blog 2"
date: 2026-11-30
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# FROM LOCAL MOCK TO AWS PRODUCTION (S3 + CLOUDFRONT + WAF + SES + SQS/LAMBDA): 5 REAL-WORLD LESSONS BUILDING A MULTI-TENANT PLATFORM

> **Author:** Hà Quang Huy (Kiro Huy)  
> **Original Post on AWS Study Group VN:** https://www.facebook.com/groups/awsstudygroupfcj/posts/2352518148846477/

Hi everyone, I am an intern in the **First Cloud AI Journey (FCAJ)** program. During my internship, our team built **AstralFood** — a multi-store (**Multi-Tenant**) online food ordering platform with three separate portals (**Customer**, **Merchant**, and **Admin**) running on AWS (**Amazon S3, Amazon CloudFront, AWS WAF, Amazon EC2, Amazon RDS PostgreSQL, Amazon SQS, AWS Lambda, and Amazon SES**).

I was responsible for the entire Frontend (**React 19 + TypeScript + Vite**) and CDN deployment. While running in local Mock mode on my laptop felt smooth, switching to the real Production API on AWS quickly exposed subtle yet painful edge cases. Below are **5 practical lessons** I ran into and solved first-hand — hopefully helpful for anyone preparing to take their AWS project from local development to production.

![AstralFood Multi-Tenant Architecture on AWS](/images/3-BlogsPosted/blog2-astralfood-architecture.jpg)

## 1. S3 + CloudFront for React SPA: Refreshing Sub-Routes Triggers 403/404 and Stale Cache Traps

When deploying a React SPA to S3 static hosting behind Amazon CloudFront, loading `/` works as expected, but pressing **F5** on nested client-side routes such as `/merchant` or `/orders` immediately returns `403`/`404`.

- **Root cause:** CloudFront forwards the exact request path to S3, and S3 looks for an object with that literal key in the bucket, returning `403`/`404` when it does not exist.
- **Solution:** Configure **Custom Error Responses** in CloudFront to map `403` and `404` errors to `/index.html` with an HTTP `200 OK` status code so React Router can handle routing in the browser.
- **Important caveat:** Separate your CloudFront distributions for the Frontend and the Backend API. If you combine them carelessly, legitimate `403`/`404` API responses can accidentally get rewritten into `/index.html`.
- **Stale build trap after deployment:** Whenever you upload a fresh `dist/` build to S3, trigger a CloudFront Invalidation for `"/*"`. Note that AWS includes **1,000 free invalidation paths/month** per account (`"/*"` counts as just 1 path, whereas invalidating dozens of individual files quickly exhausts the quota).

## 2. Replacing Base64 with Direct-to-S3 Uploads via Presigned URLs

Initially, when building dish creation and store logo forms, we used `FileReader.readAsDataURL` to encode images as Base64 strings and send them directly in API payloads. This worked for quick prototyping, but in production it inflates payload sizes by **~33%** and puts unnecessary load on both EC2 and PostgreSQL RDS (`db.t4g.micro`).

- **Standard AWS flow:** Frontend requests a **Presigned URL** from the Backend (which validates JWT permissions and generates the S3 key) → Browser performs an HTTP `PUT` (`axios.put`) uploading the binary image straight to S3 → Frontend sends the clean resulting URL to the Backend to persist in RDS.
- **Two common `403` pitfalls in production:**
  - Forgetting to configure **CORS on the S3 bucket** to allow `PUT` requests from the Frontend's CloudFront origin.
  - A mismatch between the browser's `PUT` `Content-Type` header and the `Content-Type` signed when generating the Presigned URL on the Backend, resulting in **`403 SignatureDoesNotMatch`**.

## 3. Handling User Experience While Running in AWS SES Sandbox

To verify sign-up emails and send order notifications during the internship project, our team ran Amazon SES in **Sandbox** mode (which only delivers emails to pre-verified addresses). If the UI simply says *"Check your email"* and waits passively, users easily drop off or remain unsure whether verification succeeded.

- **How we solved the UX:** Right after sign-up, the UI renders guided verification instructions alongside a status reminder banner (`SesVerificationBanner`), while listening to browser `focus` / `visibilitychange` events paired with **4-second polling** so the app automatically detects verification as soon as the user clicks the email link and switches back to the tab.
- **Before opening to real external users:** Submit a **Production Access** request to move out of the AWS SES Sandbox and verify your domain (**DKIM/SPF**) so emails can be sent to any recipient without manual verification.

## 4. Offloading Heavy Work to SQS + Lambda, Protecting APIs with CloudFront + WAF & Graceful Fallbacks

Once an order completes, the system must generate a PDF invoice saved to S3 and send a confirmation email. Executing everything synchronously inside the checkout request on EC2 (`t3.micro`) forces users to wait and risks timeouts under concurrent orders.

- **Solution:** After writing the order to PostgreSQL, EC2 pushes a message onto **Amazon SQS** (`astralfood-orders-queue`) and returns the order response immediately. In the background, **AWS Lambda** (`Node.js 22.x`) consumes messages from the queue to generate the PDF invoice on S3 and dispatch email notifications asynchronously.
- **API edge protection:** All Backend API traffic passes through **CloudFront + AWS WAF** over HTTPS before reaching EC2, avoiding raw IP exposure and filtering suspicious requests at the edge.
- **Independent FE/BE deployment tip:** When rolling out a new feature (such as a Top 4 best-selling dishes banner powered by `/products/top-selling`), deploying the Frontend to CloudFront a few hours before the Backend hits `404` and blanks out the card. We always include a lightweight **Frontend fallback** (temporarily picking 4 featured dishes from active stores if the new endpoint returns `404`), keeping the UI functional both before and after the EC2 Backend update.

![AstralFood Key AWS Flows: S3 Presigned URL Uploads, SES Sandbox UX, and Async Order Processing with SQS + Lambda](/images/3-BlogsPosted/blog2-aws-flows-presigned-ses-sqs.jpg)

## 5. Syncing State Across 3 Roles (Multi-Tenant) & the F5 Login Flash Trap

Because three user roles interact across portals (**Admin** approves a store → **Merchant** unlocks management tabs; **Customer** places an order → **Merchant** accepts it → **Customer** tracks preparation/delivery status), forcing users to press F5 to see updates breaks the experience.

- **For the MVP stage:** Rather than standing up WebSocket infrastructure from day one, we implemented conditional tiered polling tuned to each portal: **4 seconds** for customers on the order-tracking screen, **5 seconds** for merchants on the dispatch/approval queue, and **8 seconds** for admins on the merchant review tab (automatically pausing when switching tabs or leaving the view). At higher scale, the clean upgrade path is **WebSocket** or **Server-Sent Events (SSE)** to cut redundant requests.
- **The SPA F5 login-flash trap:** If the Auth Store (**Zustand**) reads login state from `localStorage` asynchronously after the initial render, `ProtectedRoute` sees `user === null` for a split second and redirects users back to `/login` even with a valid JWT. The permanent fix is to **hydrate the auth session synchronously during store initialization** before the router checks permissions.

## Quick Production Checklist for React SPA + AWS

![React SPA + AWS Production Checklist](/images/3-BlogsPosted/blog2-production-checklist.jpg)

- Are CloudFront **Custom Error Responses** (`403`/`404` → `/index.html` `200 OK`) configured on the Frontend distribution?
- Does the S3 upload bucket have **CORS enabled for `PUT`** and an exact **`Content-Type`** match with Presigned URLs?
- Is **CloudFront Invalidation `"/*"`** automated as a mandatory step after uploading a fresh `dist/` build to S3?
- Have you verified there is **no F5 login redirect flash** on RBAC-protected routes?
- Are slow background tasks (PDF invoices, emails) offloaded to **SQS + Lambda** instead of blocking the main API?
- Have you configured **AWS Budgets** billing alerts before running continuous testing?

## References

- [CloudFront Custom Error Responses](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/custom-error-pages.html)
- [Uploading objects with presigned URLs (S3)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html)
- [Moving out of the Amazon SES sandbox](https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html)
- [Using AWS Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)

`#AWS` `#AWSStudyGroup` `#AWSVietnam` `#FCAJ` `#FirstCloudJourney` `#AmazonS3` `#CloudFront` `#AmazonSES` `#Serverless` `#CloudArchitecture`
