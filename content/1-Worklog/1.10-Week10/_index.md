---
title: "Week 10 Worklog"
date: 2026-11-23
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives (23/11/2026 – 27/11/2026):

* Run full live QA across all 3 portals on Google Chrome, removing hardcoded metrics and fixing role-routing issues.
* Add a real customer review system (`reviews`), `category_tag`, expanded Admin APIs, and fix Gemini AI calls in Production.

### Tasks carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Perform live Chrome QA across all 3 portals; document 15 UI/flow fixes in `HUONG_DAN_FIX_UI_QA_TV3.md` (Navbar search, Base64-to-S3, fake stats, order polling). | 23/11/2026 | 23/11/2026 | [Chrome DevTools](https://developer.chrome.com/docs/devtools/) |
| Tuesday | Add `category_tag` on Store, improve Vietnamese Smart Fallback for AI Copilot, and add 4 Admin endpoints (`DELETE /stores/:id/reject`, `GET/DELETE /users/:id`, `POST .../verify-ses`, commit `bbdbc27`). | 24/11/2026 | 24/11/2026 | [Prisma CRUD](https://www.prisma.io/docs/orm/prisma-client/queries/crud) |
| Wednesday | Create the `reviews` table (`POST /orders/:id/review`, `GET /stores/:id/reviews`), default `Store.rating` to 0 (removing static stars), and add 3 default categories + CRUD (`9ff85f2`). | 25/11/2026 | 25/11/2026 | [Prisma Transactions](https://www.prisma.io/docs/orm/prisma-client/queries/transactions) |
| Thursday | Add 3 Admin menu moderation endpoints (`GET /admin/stores/:id/menu`, hide/delete dishes safely) and sync RDS with sample review records. | 26/11/2026 | 26/11/2026 | [Express.js Docs](https://expressjs.com/) |
| Friday | Resolve 403 auth errors (rotate API key) and unavailable-model failures by switching to the REST v1beta endpoint with multi-model fallback (preferring `gemini-flash-lite-latest`, commit `a330876`) and deploy to EC2. | 27/11/2026 | 27/11/2026 | [Gemini REST API](https://ai.google.dev/api/generate-content) |

### Week 10 Achievements:

* Production Backend runs reliably; Gemini AI responds with HTTP 200 OK (~1.2s using `gemini-flash-lite-latest`), and ratings/categories reflect live RDS data.
* Delivered final UI/UX polish checklist to TV3 for all 3 portals and updated the shared team bug tracker.
