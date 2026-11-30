---
title: "Worklog Tuần 9"
date: 2026-11-16
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9 (16/11/2026 – 20/11/2026):

* Đảm bảo mỗi Chủ quán chỉ được quản lý cửa hàng, thực đơn và đơn hàng thuộc quyền sở hữu của mình.
* Triển khai luồng Chủ quán tạo quán mới → chờ Admin duyệt (`isActive = false` → `true`) rồi mới được thêm món.

### Các công việc đã triển khai trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Xây dựng helper `assertStoreOwnership` dùng chung trong `orders.routes.ts` và `stores.routes.ts`, chặn truy cập chéo quán bằng HTTP 403. | 16/11/2026 | 16/11/2026 | [OWASP Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) |
| 3 | Tách 6 tài khoản Chủ quán độc lập (`merchant@astralfood.com` và `merchant2`–`merchant6@astralfood.com`) trong `seed.ts`, thêm `GET /stores/mine` (`9d98487`). | 17/11/2026 | 17/11/2026 | [Prisma Docs](https://www.prisma.io/docs) |
| 4 | Chặn commit nhầm tài liệu nội bộ `docs/` bằng `.gitignore` và dọn sạch Git index (`590a1d4`). | 18/11/2026 | 18/11/2026 | [Git Ignore Docs](https://git-scm.com/docs/gitignore) |
| 5 | Triển khai quy trình Admin duyệt quán (`5537d4c`): `POST /stores` đặt mặc định `isActive = false`, `assertStoreApprovedForMenu` khóa CRUD menu khi chưa duyệt. | 19/11/2026 | 19/11/2026 | [Express Middleware](https://expressjs.com/en/guide/using-middleware.html) |
| 6 | Viết hướng dẫn cho TV3 về luồng Multi-Tenant onboarding và màn hình chờ duyệt polling; review merge PR #21, #23 (`14a970a`, `bcb6dcc`). | 20/11/2026 | 20/11/2026 | [GitHub PRs](https://github.com/KiroYHR/astral-food/pulls) |

### Kết quả đạt được tuần 9:

* Tách bạch dữ liệu giữa các Chủ quán trên cùng cơ sở dữ liệu RDS Multi-Tenant.
* Kiểm soát quy trình mở quán từ lúc đăng ký tới bước Admin duyệt trước khi cửa hàng bán món.
