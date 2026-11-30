---
title: "Blogs Posted"
date: 2026-11-30
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Below are the 3 technical blog posts written and shared by the **AstralFood** project team on [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj), documenting real-world architecture decisions and troubleshooting lessons on AWS:

### [Blog 1 - FRONTEND HTTPS (CLOUDFRONT), BACKEND EC2 HTTP: WRAPPING HTTPS FOR YOUR API WITH CLOUDFRONT](3.1-Blog1/)
This post shares the AstralFood team's experience wrapping HTTPS for a Node.js backend running HTTP port 8000 on EC2 using Amazon CloudFront Custom Origin to prevent Mixed Content blocks without fixed ALB costs. It covers the core policies (`Managed-CachingDisabled` + `Managed-AllViewer`), 4 common technical pitfalls (dropped JWT 401s, cached GET responses, CORS/502/504 errors, exposed SG `0.0.0.0/0`), and hardening origin access with the CloudFront Managed Prefix List plus a secret `X-Origin-Verify` header.

- **Author:** Trần Lê Gia Huy (Huy Trần) — **Published Post:** [AWS Study Group VN (Blog 1)](https://www.facebook.com/groups/awsstudygroupfcj/posts/2352492748849017/)

### [Blog 2 - FROM LOCAL MOCK TO AWS PRODUCTION (S3 + CLOUDFRONT + WAF + SES + SQS/LAMBDA): 5 REAL-WORLD LESSONS BUILDING A MULTI-TENANT PLATFORM](3.2-Blog2/)
This post shares 5 practical lessons from migrating the AstralFood Multi-Tenant food ordering platform (React 19 + AWS) from local mock mode to Production: CloudFront + S3 SPA 403/404 error mapping and `"/*"` invalidation, direct S3 Presigned URL image uploads instead of Base64, AWS SES Sandbox UX handling, async PDF/email offloading via SQS + Lambda behind CloudFront WAF with frontend fallbacks, and 3-role state sync plus synchronous Zustand auth hydration on page refresh.

- **Author:** Hà Quang Huy (Kiro Huy) — **Published Post:** [AWS Study Group VN (Blog 2)](https://www.facebook.com/groups/awsstudygroupfcj/posts/2352518148846477/)

### [Blog 3 - AMAZON SQS + AWS LAMBDA + SES SANDBOX: 3 REAL-WORLD PITFALLS IN A SERVERLESS POST-ORDER PIPELINE AND HOW TO FIX THEM](3.3-Blog3/)
This post covers 3 practical pitfalls when building an asynchronous Serverless post-order pipeline on AWS (`ap-southeast-1`): fixing SQS Competing Consumers by merging into a unified Lambda using `Promise.allSettled` + `ReportBatchItemFailures`, preventing infinite retry loops on SES Sandbox `MessageRejected` errors, generating lightweight `6.5 KB` watermarked PDF invoices with PDFKit, scoping safe S3 public reads (`s3:GetObject` on `invoices/*` via Bucket Policy while keeping ACLs blocked), and Production hardening (`180s` `VisibilityTimeout`, DLQ with `maxReceiveCount = 3`).

- **Author:** Vũ Huy Đức (Huy Đứck) — **Published Post:** [AWS Study Group VN (Blog 3)](https://www.facebook.com/groups/awsstudygroupfcj/posts/2353307685434190/)
