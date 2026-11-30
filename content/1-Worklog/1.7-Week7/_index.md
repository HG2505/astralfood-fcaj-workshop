---
title: "Week 7 Worklog"
date: 2026-11-02
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives (02/11/2026 – 06/11/2026):

* Expose HTTPS endpoints for the EC2 Backend using Amazon CloudFront + AWS WAF without fixed ALB or SSL costs.
* Replace mock login fallback with real password hashing (`bcryptjs`), JWT authentication, and 3-role RBAC middleware.

### Tasks carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Configure **Amazon CloudFront (`astralfood-backend-cdn`)** pointing to EC2 Port 8000 behind **AWS WAF (Free Plan)** edge protection. | 02/11/2026 | 02/11/2026 | [AWS WAF Docs](https://docs.aws.amazon.com/waf/) |
| Tuesday | Implement `auth.middleware.ts` (`requireAuth`, `requireRole(CUSTOMER, MERCHANT, ADMIN)`) and remove insecure mock auth fallbacks. | 03/11/2026 | 03/11/2026 | [JWT Introduction](https://jwt.io/introduction) |
| Wednesday | Update `auth.routes.ts` to hash passwords with `bcryptjs`, validate duplicate registration emails, and issue signed JWT payloads. | 04/11/2026 | 04/11/2026 | [bcryptjs (npm)](https://www.npmjs.com/package/bcryptjs) |
| Thursday | Merge ACID order transaction routes with TV2 (`5f0c9de`) and assist TV3 migrating the Frontend to real JWT login + ProtectedRoute (`81a1024`). | 05/11/2026 | 05/11/2026 | [GitHub PRs](https://github.com/KiroYHR/astral-food/pulls) |
| Friday | Verify HTTPS communication between `dl2uzojz50nh6.cloudfront.net` (Frontend) and `d2mihrc22u6swg.cloudfront.net` (Backend EC2). | 06/11/2026 | 06/11/2026 | [Amazon CloudFront Docs](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) |

### Week 7 Achievements:

* User-facing traffic communicates over HTTPS (CloudFront Frontend ↔ CloudFront/WAF Backend) with JWT and RBAC enforcement.
* Blocked unauthenticated and cross-role requests targeting Admin and Merchant endpoints.
