---
title: "Worklog Tuần 7"
date: 2026-11-02
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7 (02/11/2026 – 06/11/2026):

* Cung cấp endpoint HTTPS cho Backend EC2 thông qua Amazon CloudFront + AWS WAF mà không tốn chi phí SSL riêng.
* Thay thế chế độ đăng nhập giả lập bằng xác thực mật khẩu băm (`bcryptjs`), JWT và middleware phân quyền RBAC cho 3 vai trò.

### Các công việc đã triển khai trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Cấu hình **Amazon CloudFront (`astralfood-backend-cdn`)** trỏ Origin về EC2 Port 8000 kèm **AWS WAF (Free Plan)** bảo vệ tầng biên. | 02/11/2026 | 02/11/2026 | [AWS WAF Docs](https://docs.aws.amazon.com/waf/) |
| 3 | Viết `auth.middleware.ts` (`requireAuth`, `requireRole(CUSTOMER, MERCHANT, ADMIN)`) và bỏ fallback mock auth không hợp lệ. | 03/11/2026 | 03/11/2026 | [JWT Introduction](https://jwt.io/introduction) |
| 4 | Cập nhật `auth.routes.ts`: băm mật khẩu bằng `bcryptjs`, kiểm tra trùng email khi đăng ký và trả JWT token kèm thông tin user. | 04/11/2026 | 04/11/2026 | [bcryptjs (npm)](https://www.npmjs.com/package/bcryptjs) |
| 5 | Phối hợp TV2 hợp nhất nghiệp vụ Orders ACID (`5f0c9de`) và hỗ trợ TV3 nâng cấp Frontend sang đăng nhập JWT + ProtectedRoute (`81a1024`). | 05/11/2026 | 05/11/2026 | [GitHub PRs](https://github.com/KiroYHR/astral-food/pulls) |
| 6 | Kiểm thử giao tiếp HTTPS giữa `dl2uzojz50nh6.cloudfront.net` (Frontend) và `d2mihrc22u6swg.cloudfront.net` (Backend) trên EC2. | 06/11/2026 | 06/11/2026 | [Amazon CloudFront Docs](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) |

### Kết quả đạt được tuần 7:

* Hệ thống giao tiếp qua HTTPS ở phía người dùng (CloudFront Frontend ↔ CloudFront/WAF Backend) và áp dụng phân quyền RBAC trên API.
* Ngăn chặn các request chưa xác thực hoặc sai vai trò truy cập vào API quản trị và chủ quán.
