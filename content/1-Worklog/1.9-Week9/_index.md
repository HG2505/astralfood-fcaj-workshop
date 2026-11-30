---
title: "Week 9 Worklog"
date: 2026-11-16
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives (16/11/2026 – 20/11/2026):

* Ensure each Merchant can only view and manage their own restaurant, menu items, and incoming orders.
* Enforce an Admin approval workflow for newly registered stores (`isActive = false` → `true`) prior to menu creation.

### Tasks carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Implement shared `assertStoreOwnership` helpers in `orders.routes.ts` and `stores.routes.ts`, returning HTTP 403 on cross-store access. | 16/11/2026 | 16/11/2026 | [OWASP Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) |
| Tuesday | Separate 6 independent Merchant accounts (`merchant@astralfood.com` and `merchant2`–`merchant6@astralfood.com`) in `seed.ts` and add `GET /stores/mine` (`9d98487`). | 17/11/2026 | 17/11/2026 | [Prisma Docs](https://www.prisma.io/docs) |
| Wednesday | Exclude internal `docs/` files in `.gitignore` and clean up tracked files from the Git index (`590a1d4`). | 18/11/2026 | 18/11/2026 | [Git Ignore Docs](https://git-scm.com/docs/gitignore) |
| Thursday | Implement Admin store approval (`5537d4c`): `POST /stores` forces `isActive = false` and `assertStoreApprovedForMenu` guards menu CRUD before approval. | 19/11/2026 | 19/11/2026 | [Express Middleware](https://expressjs.com/en/guide/using-middleware.html) |
| Friday | Document Multi-Tenant onboarding and approval-waiting polling flows for TV3; review and merge PR #21 and #23 (`14a970a`, `bcb6dcc`). | 20/11/2026 | 20/11/2026 | [GitHub PRs](https://github.com/KiroYHR/astral-food/pulls) |

### Week 9 Achievements:

* Isolated restaurant data per owner across the shared Multi-Tenant RDS database.
* Enforced store moderation so new merchants wait for Admin approval before publishing dishes.
