---
title: "Worklog Tuần 6"
date: 2026-10-26
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6 (26/10/2026 – 30/10/2026):

* Khởi tạo các tài nguyên AWS thật tại Region ap-southeast-1 (Singapore) và kết nối Backend EC2 tới RDS.
* Nạp bộ dữ liệu mẫu thực tế gồm 6 quán ăn tại TP.HCM, 25 món ăn và 31 hình ảnh lưu trên Amazon S3.

### Các công việc đã triển khai trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Khởi tạo **Amazon RDS PostgreSQL 18.3** (`astralfood-db`, db.t4g.micro Single-AZ) và cấu hình Security Group `astralfood-rds-sg`. | 26/10/2026 | 26/10/2026 | [Amazon RDS Docs](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_PostgreSQL.html) |
| 3 | Tạo **Amazon S3 Media Bucket** (`astralfood-media-<account-id>`), bật Public Read cho ảnh thực đơn và cấu hình CORS cho PUT/GET. | 27/10/2026 | 27/10/2026 | [S3 CORS Docs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cors.html) |
| 4 | Tạo hàng đợi **Amazon SQS** (`astralfood-orders-queue`) và viết `sqsService.ts` đẩy event ORDER_CREATED / ORDER_STATUS_UPDATED. | 28/10/2026 | 28/10/2026 | [Amazon SQS Docs](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) |
| 5 | Triển khai máy chủ **Amazon EC2 (`astralfood-backend-ec2`, t3.micro, Ubuntu)**, cấu hình Node.js + PM2 + systemd chạy cổng 8000. | 29/10/2026 | 29/10/2026 | [PM2 Docs](https://pm2.keymetrics.io/docs/usage/quick-start/) |
| 6 | Viết `prisma/seed.ts` nạp 6 quán ăn thực tế tại TP.HCM, 25 món ăn và tự động upload 31 ảnh lên S3; đồng bộ schema lên RDS (`2cb6e42`). | 30/10/2026 | 30/10/2026 | [Prisma Seeding](https://www.prisma.io/docs/orm/prisma-migrate/workflows/seeding) |

### Kết quả đạt được tuần 6:

* Backend vận hành ổn định trên Amazon EC2 kết nối Amazon RDS PostgreSQL, Amazon S3 và hàng đợi Amazon SQS.
* Hoàn tất dữ liệu thực tế cho cả 3 cổng Customer, Merchant và Admin sẵn sàng tích hợp liên nhóm.
