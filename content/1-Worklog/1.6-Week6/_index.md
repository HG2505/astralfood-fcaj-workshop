---
title: "Week 6 Worklog"
date: 2026-10-26
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives (26/10/2026 – 30/10/2026):

* Provision core AWS resources in Region ap-southeast-1 (Singapore) and connect the EC2 Backend to RDS.
* Seed realistic HCMC store data covering 6 restaurants, 25 dishes, and 31 images stored in Amazon S3.

### Tasks carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Provision **Amazon RDS PostgreSQL 18.3** (`astralfood-db`, db.t4g.micro Single-AZ) and configure Security Group `astralfood-rds-sg`. | 26/10/2026 | 26/10/2026 | [Amazon RDS Docs](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_PostgreSQL.html) |
| Tuesday | Create **Amazon S3 Media Bucket** (`astralfood-media-<account-id>`), configure scoped Public Read for menu images, and enable PUT/GET CORS. | 27/10/2026 | 27/10/2026 | [S3 CORS Docs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cors.html) |
| Wednesday | Provision **Amazon SQS** (`astralfood-orders-queue`) and build `sqsService.ts` publishing ORDER_CREATED and ORDER_STATUS_UPDATED events. | 28/10/2026 | 28/10/2026 | [Amazon SQS Docs](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) |
| Thursday | Deploy **Amazon EC2 (`astralfood-backend-ec2`, t3.micro, Ubuntu)** with Node.js + PM2 + systemd serving port 8000. | 29/10/2026 | 29/10/2026 | [PM2 Docs](https://pm2.keymetrics.io/docs/usage/quick-start/) |
| Friday | Write `prisma/seed.ts` with 6 realistic HCMC restaurants, 25 dishes, and automated upload of 31 images to S3; push schema to RDS (`2cb6e42`). | 30/10/2026 | 30/10/2026 | [Prisma Seeding](https://www.prisma.io/docs/orm/prisma-migrate/workflows/seeding) |

### Week 6 Achievements:

* Backend runs steadily on Amazon EC2 connected to Amazon RDS PostgreSQL, Amazon S3, and Amazon SQS.
* Completed real HCMC seed data across Customer, Merchant, and Admin portals ready for team integration.
