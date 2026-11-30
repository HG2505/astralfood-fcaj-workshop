---
title: "Week 4 Worklog"
date: 2026-10-12
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives (12/10/2026 – 16/10/2026):

* Set up AWS IAM permissions for all 3 team members following Least Privilege principles.
* Initialize the Node.js + Express + TypeScript + Prisma ORM Backend codebase and configure the local PostgreSQL database.

### Tasks carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Create an AWS IAM Account Alias; set up core infrastructure permissions for TV1 alongside two scoped groups: AstralFood-Frontend-Group (S3, CloudFront) for TV3 and AstralFood-Serverless-Group (SQS, Lambda, CloudWatch Logs) for TV2. | 12/10/2026 | 12/10/2026 | [AWS IAM Docs](https://docs.aws.amazon.com/iam/) |
| Tuesday | Initialize `backend/` with TypeScript (`moduleResolution: NodeNext`), Express, CORS, and centralized configuration (`config/index.ts`). | 13/10/2026 | 13/10/2026 | [TypeScript Docs](https://www.typescriptlang.org/docs/) |
| Wednesday | Author `prisma/schema.prisma`; resolved Windows port 5432 conflicts by configuring `docker-compose.yml` on port 5434 for local dev. | 14/10/2026 | 14/10/2026 | [Prisma Schema](https://www.prisma.io/docs/orm/prisma-schema) |
| Thursday | Implement the `prisma.ts` client singleton, root health-check endpoint `/`, and `/api/v1` router (`routes/index.ts`). | 15/10/2026 | 15/10/2026 | [Prisma Client](https://www.prisma.io/docs/orm/prisma-client) |
| Friday | Verify Prisma queries against local PostgreSQL, sync `feat/tv1-backend-core`, and write the Week 4 progress summary. | 16/10/2026 | 16/10/2026 | [Docker Compose](https://docs.docker.com/compose/) |

### Week 4 Achievements:

* Completed a clean-compiling TypeScript Backend skeleton (`tsc`) and scoped AWS IAM access for all 3 team members.
* Resolved the local PostgreSQL port 5432 conflict so everyone tests consistently on port 5434.
