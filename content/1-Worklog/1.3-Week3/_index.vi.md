---
title: "Worklog Tuần 3"
date: 2026-10-05
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3 (05/10/2026 – 09/10/2026):

* Xác định bài toán thực tế, phạm vi 3 phân hệ người dùng và bản thiết kế kiến trúc hệ thống AstralFood trên AWS.
* Thống nhất thiết kế CSDL quan hệ, tài liệu API Contract và quy trình làm việc Git cho 3 thành viên.

### Các công việc đã triển khai trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Họp nhóm 3 thành viên — gồm **TV1 (Trần Lê Gia Huy – Backend Core & Cloud Architect)**, TV2 (Orders & Serverless) và TV3 (Frontend) — chốt đề tài **AstralFood** và luồng 3 vai trò (Customer, Merchant, Admin). | 05/10/2026 | 05/10/2026 | [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected/) |
| 3 | Vẽ sơ đồ Kiến trúc AWS tổng thể trên draw.io bằng bộ AWS Architecture Icons mới nhất; cân đối chi phí trong hạn mức Free Tier và $200 Credit. | 06/10/2026 | 06/10/2026 | [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/) |
| 4 | Thiết kế lược đồ ERD gồm 6 bảng ban đầu (users, stores, categories, products, orders, order_items) cùng các sơ đồ Use Case và Sequence UML. | 07/10/2026 | 07/10/2026 | [Prisma Docs](https://www.prisma.io/docs) |
| 5 | Khởi tạo repository GitHub `KiroYHR/astral-food`, cấu hình `.gitignore` bảo vệ file `.env` và tách 3 nhánh riêng cho từng thành viên (backend-core, orders-serverless, frontend). | 08/10/2026 | 08/10/2026 | [GitHub Docs](https://docs.github.com/) |
| 6 | Rà soát và chốt tài liệu API Contract (`/api/v1`) cùng TV3 để thống nhất request/response giữa Frontend React và Backend Express. | 09/10/2026 | 09/10/2026 | [Express.js Docs](https://expressjs.com/) |

### Kết quả đạt được tuần 3:

* Hoàn thành bản thiết kế kiến trúc hệ thống, sơ đồ ERD/UML và tài liệu API Contract làm cơ sở triển khai cho cả nhóm.
* Thống nhất quy trình làm việc qua Git Pull Request, hạn chế commit trực tiếp lên nhánh `main`.
