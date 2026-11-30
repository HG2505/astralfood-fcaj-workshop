---
title: "Week 5 Worklog"
date: 2026-10-19
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives (19/10/2026 – 23/10/2026):

* Implement Core REST APIs covering Stores, Categories, Products, Media Presigned URLs, AI, and Admin endpoints.
* Build a Serializer layer to bridge naming differences between Prisma and the React Frontend.

### Tasks carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Build `backend/src/utils/serializer.ts` outputting both camelCase and snake_case fields for User, Store, Category, Product, and Order payloads. | 19/10/2026 | 19/10/2026 | [MDN JSON](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON) |
| Tuesday | Develop `stores.routes.ts` for public store listings, menu details, category CRUD, and product CRUD (with `/categories` aliases). | 20/10/2026 | 20/10/2026 | [Express Routing](https://expressjs.com/en/guide/routing.html) |
| Wednesday | Build `media.routes.ts` and `s3Service.ts` using `@aws-sdk/s3-request-presigner` to issue 300s S3 Presigned PUT URLs for direct browser uploads. | 21/10/2026 | 21/10/2026 | [S3 Presigned URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html) |
| Thursday | Implement initial Gemini API integration (`aiService.ts` + `ai.routes.ts`) and build `admin.routes.ts` (`GET /users`, `GET /stores`, `PATCH /stores/:id/status`). | 22/10/2026 | 22/10/2026 | [Gemini API Docs](https://ai.google.dev/gemini-api/docs) |
| Friday | Test all 20 Backend Core APIs against the shared API contract and TV3's integration requirements, and merge PR #2 and #6 into `main`. | 23/10/2026 | 23/10/2026 | [GitHub Repo](https://github.com/KiroYHR/astral-food) |

### Week 5 Achievements:

* Completed 20 core REST endpoints compatible with the React Frontend through `serializer.ts`.
* Enabled direct-to-S3 image uploads bypassing the Node.js server to reduce backend bandwidth load.
