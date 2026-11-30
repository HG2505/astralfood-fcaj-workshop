---
title: "Worklog Tuần 8"
date: 2026-11-09
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8 (09/11/2026 – 13/11/2026):

* Phối hợp xử lý sự cố AWS Lambda, SQS retry loop và lỗi `403` tải hóa đơn PDF trên Amazon S3.
* Tích hợp quy trình tự động gửi link xác thực AWS SES khi đăng ký kèm Email Chào Mừng tự động sau khi xác thực xong.

### Các công việc đã triển khai trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Phối hợp TV2 kiểm tra CloudWatch Logs của Lambda `astralfood-order-processor`; gộp worker bằng `Promise.allSettled` và bỏ qua an toàn lỗi SES `MessageRejected` (`4af2bcb`). | 09/11/2026 | 09/11/2026 | [Amazon SES Sandbox](https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html) |
| 3 | Gắn Bucket Policy cho phép đọc đúng tiền tố `invoices/*` (phục vụ tải trực tiếp hóa đơn trên môi trường demo, kèm tên file UUID) và đồng bộ mẫu PDF Solar Starburst (`f3a2641`). | 10/11/2026 | 10/11/2026 | [S3 Bucket Policies](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-policies.html) |
| 4 | Viết `sesService.ts`: gọi `VerifyEmailIdentityCommand` tự động khi đăng ký (`POST /auth/register`) và thêm API `GET /auth/email-verification-status` (`1bf5ae0`). | 11/11/2026 | 11/11/2026 | [AWS SDK SES v3](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/client/ses/) |
| 5 | Bổ sung tính năng tự gửi **Email Chào Mừng** AstralFood kèm cache chống gửi trùng `welcomeEmailSentCache` khi `?notifyWelcome=true` (`8b2b91e`). | 12/11/2026 | 12/11/2026 | [Amazon SES Docs](https://docs.aws.amazon.com/ses/) |
| 6 | Viết hướng dẫn TV3 tích hợp auto-check khi người dùng quay lại tab (`focus`/`visibilitychange`) và banner nhắc verify SES (`f227305`, `c08569e`). | 13/11/2026 | 13/11/2026 | [GitHub Repo](https://github.com/KiroYHR/astral-food) |

### Kết quả đạt được tuần 8:

* Dừng được vòng lặp retry SQS khi SES Sandbox từ chối email chưa verify và giúp các đơn hoàn tất xuất được hóa đơn PDF tải từ S3.
* Cải thiện trải nghiệm xác thực AWS SES trong môi trường Sandbox và tự động gửi Email Chào Mừng.
