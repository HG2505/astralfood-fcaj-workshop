---
title: "Worklog Tuần 11 (Dự kiến)"
date: 2026-11-30
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

{{% notice note %}}
Tuần 11 (30/11/2026 – 04/12/2026) là **kế hoạch dự kiến** tính đến thời điểm cập nhật báo cáo (30/11/2026). Kết quả thực tế sẽ được cập nhật bổ sung sau khi hoàn thành.
{{% /notice %}}

### Mục tiêu dự kiến tuần 11 (30/11/2026 – 04/12/2026):

* Kiểm thử thông suốt các luồng nghiệp vụ Production giữa Frontend, Backend EC2, RDS và Lambda/SQS/SES.
* Theo dõi chi phí thực tế trên AWS Cost Explorer và lập bảng dự toán trên AWS Pricing Calculator.

### Kế hoạch công việc dự kiến trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành (dự kiến) | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Kiểm tra tích hợp các API mới trên Production bằng curl và script Node.js (`/stores`, `/stores/:id/reviews`, `/ai/generate-description`, `/admin/*`). | 30/11/2026 | 30/11/2026 | [Backend API (CloudFront)](https://d2mihrc22u6swg.cloudfront.net/) |
| 3 | Kiểm tra Amazon CloudWatch Logs của Lambda `astralfood-order-processor` và log PM2 trên EC2 để đảm bảo không còn lỗi ngoại lệ chưa xử lý. | 01/12/2026 | 01/12/2026 | [CloudWatch Logs Docs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html) |
| 4 | Đối chiếu chi phí thực tế từng dịch vụ trong AWS Cost Explorer và AWS Budgets để giữ mức sử dụng trong hạn mức Free Tier / Credit. | 02/12/2026 | 02/12/2026 | [AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html) |
| 5 | Lập bảng dự toán chi phí trên AWS Pricing Calculator và đối soát lại với sơ đồ kiến trúc (draw.io / `.xml`). | 03/12/2026 | 03/12/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| 6 | Họp nhóm kiểm thử End-to-End 3 phân hệ (Customer → Merchant → Admin) trên domain CloudFront live. | 04/12/2026 | 04/12/2026 | [Frontend Live (CloudFront)](https://dl2uzojz50nh6.cloudfront.net/) |

### Kết quả dự kiến tuần 11:

* Dự kiến xác minh toàn bộ luồng End-to-End hoạt động ổn định, không phát sinh lỗi vận hành hoặc chi phí bất thường.
* Dự kiến hoàn thiện bảng tính AWS Pricing Calculator và sơ đồ kiến trúc (draw.io / `.xml`) chuẩn bị cho giai đoạn tổng kết.
