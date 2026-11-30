---
title: "Worklog Tuần 2"
date: 2026-09-28
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2 (28/09/2026 – 02/10/2026):

* Thực hành cấu hình Amazon VPC, Security Group giữa tầng Web/API và tầng Database.
* Tìm hiểu và thực hành Amazon S3, cơ sở dữ liệu quan hệ Amazon RDS, hàng đợi bất đồng bộ SQS kết hợp Lambda và phân phối nội dung qua CloudFront.

### Các công việc đã triển khai trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Tìm hiểu và thực hành cấu hình Amazon VPC (Subnet, Route Table, Internet Gateway, Security Group chaining) để tách lớp ứng dụng và dữ liệu. | 28/09/2026 | 28/09/2026 | [Amazon VPC Docs](https://docs.aws.amazon.com/vpc/) |
| 3 | Tìm hiểu và thực hành cấu hình Amazon S3 (Buckets, Bucket Policy, CORS, Presigned URL) và các lớp lưu trữ tối ưu chi phí. | 29/09/2026 | 29/09/2026 | [Amazon S3 Docs](https://docs.aws.amazon.com/s3/) |
| 4 | Thực hành tạo Amazon RDS PostgreSQL (db.t4g.micro Single-AZ), kết nối qua SSL và kiểm tra cơ chế backup tự động. | 30/09/2026 | 30/09/2026 | [Amazon RDS Docs](https://docs.aws.amazon.com/rds/) |
| 5 | Tìm hiểu và thử nghiệm mô hình Event-Driven với Amazon SQS, AWS Lambda (Trigger SQS) và dịch vụ gửi email Amazon SES (chế độ Sandbox). | 01/10/2026 | 01/10/2026 | [AWS Lambda Docs](https://docs.aws.amazon.com/lambda/) |
| 6 | Tìm hiểu và thực hành cấu hình Amazon CloudFront CDN, Custom Error Responses cho SPA và AWS WAF bảo vệ tầng biên; tổng hợp bài lab tuần 2. | 02/10/2026 | 02/10/2026 | [Amazon CloudFront Docs](https://docs.aws.amazon.com/cloudfront/) |

### Kết quả đạt được tuần 2:

* Hiểu rõ vai trò và cách kết nối giữa VPC, RDS, S3, SQS, Lambda, SES và CloudFront trong một hệ thống web thực tế.
* Chuẩn bị sẵn kiến thức nền tảng để bước sang giai đoạn thiết kế và đề xuất đề tài nhóm.
