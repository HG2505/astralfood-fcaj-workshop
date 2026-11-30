---
title: "Week 11 Worklog (Planned)"
date: 2026-11-30
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

{{% notice note %}}
Week 11 (30/11/2026 – 04/12/2026) represents the **planned schedule** as of the report update date (30/11/2026). Actual outcomes will be updated upon completion.
{{% /notice %}}

### Planned Week 11 Objectives (30/11/2026 – 04/12/2026):

* Validate end-to-end production workflows across Frontend, EC2 Backend, RDS, and Serverless Lambda/SQS/SES.
* Review actual spending in AWS Cost Explorer and finalize AWS Pricing Calculator cost estimates.

### Planned Tasks This Week:

| Day | Task | Start Date | Target Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Execute live production API verification via curl and Node scripts (`/stores`, `/stores/:id/reviews`, `/ai/generate-description`, `/admin/*`). | 30/11/2026 | 30/11/2026 | [Backend API (CloudFront)](https://d2mihrc22u6swg.cloudfront.net/) |
| Tuesday | Inspect Amazon CloudWatch Logs for `astralfood-order-processor` Lambda and EC2 PM2 logs to confirm no unhandled exceptions remain. | 01/12/2026 | 01/12/2026 | [CloudWatch Logs Docs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html) |
| Wednesday | Audit service-by-service usage in AWS Cost Explorer and AWS Budgets to confirm spend stays within Free Tier / Credit limits. | 02/12/2026 | 02/12/2026 | [AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html) |
| Thursday | Compile AWS Pricing Calculator estimates and align the architecture diagram (draw.io / `.xml`) with deployed services. | 03/12/2026 | 03/12/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| Friday | Conduct team End-to-End testing across all 3 portals (Customer → Merchant → Admin) on live CloudFront endpoints. | 04/12/2026 | 04/12/2026 | [Frontend Live (CloudFront)](https://dl2uzojz50nh6.cloudfront.net/) |

### Expected Week 11 Outcomes:

* Expected to verify End-to-End stability without unhandled errors or unexpected Cloud charges.
* Expected to finalize AWS Pricing Calculator estimates and architecture diagrams (draw.io / `.xml`) ahead of final review.
