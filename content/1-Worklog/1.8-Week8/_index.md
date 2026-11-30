---
title: "Week 8 Worklog"
date: 2026-11-09
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives (09/11/2026 – 13/11/2026):

* Collaborate on resolving AWS Lambda execution failures, SQS retry loops, and `403` errors when downloading S3 PDF invoices.
* Automate AWS SES verification email dispatch upon sign-up plus Welcome Emails once verified.

### Tasks carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Inspect `astralfood-order-processor` Lambda CloudWatch Logs with TV2; unify worker via `Promise.allSettled` and safely skip SES `MessageRejected` errors (`4af2bcb`). | 09/11/2026 | 09/11/2026 | [Amazon SES Sandbox](https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html) |
| Tuesday | Scope S3 Bucket Policy to `invoices/*` (for direct demo invoice downloads using UUID filenames) and align the Solar Starburst PDF layout (`f3a2641`). | 10/11/2026 | 10/11/2026 | [S3 Bucket Policies](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-policies.html) |
| Wednesday | Write `sesService.ts` calling `VerifyEmailIdentityCommand` automatically on registration (`POST /auth/register`) and expose `GET /auth/email-verification-status` (`1bf5ae0`). | 11/11/2026 | 11/11/2026 | [AWS SDK SES v3](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/client/ses/) |
| Thursday | Add automated AstralFood **Welcome Email** dispatch backed by `welcomeEmailSentCache` deduplication when `?notifyWelcome=true` (`8b2b91e`). | 12/11/2026 | 12/11/2026 | [Amazon SES Docs](https://docs.aws.amazon.com/ses/) |
| Friday | Document auto-check polling on browser tab `focus`/`visibilitychange` and SES status banners for TV3 (`f227305`, `c08569e`). | 13/11/2026 | 13/11/2026 | [GitHub Repo](https://github.com/KiroYHR/astral-food) |

### Week 8 Achievements:

* Stopped infinite SQS retry loops caused by SES Sandbox rejections and enabled PDF invoice downloads from S3 on completed orders.
* Smoothed out the SES Sandbox verification flow with automated Welcome Emails.
