---
title: "Worklog Tuần 4"
date: 2026-10-12
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4 (12/10/2026 – 16/10/2026):

* Thiết lập hệ thống phân quyền AWS IAM cho 3 thành viên theo nguyên tắc Least Privilege.
* Khởi tạo codebase Backend Node.js + Express + TypeScript + Prisma ORM và xử lý môi trường database cục bộ.

### Các công việc đã triển khai trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Tạo Account Alias trên AWS IAM; thiết lập quyền hạ tầng lõi cho TV1 và tách 2 IAM Group: AstralFood-Frontend-Group (S3, CloudFront) cho TV3, AstralFood-Serverless-Group (SQS, Lambda, CloudWatch Logs) cho TV2. | 12/10/2026 | 12/10/2026 | [AWS IAM Docs](https://docs.aws.amazon.com/iam/) |
| 3 | Khởi tạo project `backend/` với TypeScript (`moduleResolution: NodeNext`), Express, CORS và file cấu hình môi trường tập trung (`config/index.ts`). | 13/10/2026 | 13/10/2026 | [TypeScript Docs](https://www.typescriptlang.org/docs/) |
| 4 | Viết `prisma/schema.prisma`; phát hiện xung đột cổng 5432 PostgreSQL trên Windows nên cấu hình `docker-compose.yml` chạy cổng 5434 cho môi trường dev local. | 14/10/2026 | 14/10/2026 | [Prisma Schema](https://www.prisma.io/docs/orm/prisma-schema) |
| 5 | Cài đặt `prisma.ts` client singleton, tạo health-check endpoint `/` và bộ định tuyến chuẩn `/api/v1` (`routes/index.ts`). | 15/10/2026 | 15/10/2026 | [Prisma Client](https://www.prisma.io/docs/orm/prisma-client) |
| 6 | Kiểm thử kết nối Prisma tới PostgreSQL local, đồng bộ nhánh `feat/tv1-backend-core` và tổng hợp tiến độ tuần 4. | 16/10/2026 | 16/10/2026 | [Docker Compose](https://docs.docker.com/compose/) |

### Kết quả đạt được tuần 4:

* Hoàn thiện khung Backend TypeScript biên dịch sạch (`tsc`) và phân quyền tài khoản AWS cho cả 3 thành viên theo đúng phạm vi công việc.
* Khắc phục lỗi xung đột cổng PostgreSQL 5432, giúp cả nhóm chạy và test local thống nhất qua cổng 5434.
