---
title: "Worklog Tuần 10"
date: 2026-11-23
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10 (23/11/2026 – 27/11/2026):

* Kiểm thử ứng dụng trực tiếp trên Google Chrome, xử lý các số liệu giả lập và lỗi điều hướng giữa 3 vai trò.
* Bổ sung hệ thống đánh giá thật (`reviews`), thẻ `category_tag`, bộ API Admin mở rộng và khắc phục lỗi gọi Gemini API trên Production.

### Các công việc đã triển khai trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Thực hiện Live QA trên Chrome qua cả 3 phân hệ; phát hiện và tổng hợp 15 điểm cần sửa vào `HUONG_DAN_FIX_UI_QA_TV3.md` (sửa Navbar search, chuyển Base64 sang S3, thay số liệu giả, polling đơn hàng). | 23/11/2026 | 23/11/2026 | [Chrome DevTools](https://developer.chrome.com/docs/devtools/) |
| 3 | Thêm cột `category_tag` cho Store, nâng cấp Smart Fallback tiếng Việt cho AI Copilot và thêm 4 API Admin (`DELETE /stores/:id/reject`, `GET/DELETE /users/:id`, `POST .../verify-ses`, commit `bbdbc27`). | 24/11/2026 | 24/11/2026 | [Prisma CRUD](https://www.prisma.io/docs/orm/prisma-client/queries/crud) |
| 4 | Tạo bảng `reviews` (`POST /orders/:id/review`, `GET /stores/:id/reviews`), đặt `Store.rating` mặc định 0 (bỏ sao cứng), tạo 3 danh mục mặc định và CRUD danh mục (`9ff85f2`). | 25/11/2026 | 25/11/2026 | [Prisma Transactions](https://www.prisma.io/docs/orm/prisma-client/queries/transactions) |
| 5 | Bổ sung 3 API Admin quản lý thực đơn dạng List (`GET /admin/stores/:id/menu`, tạm ẩn và xóa món an toàn) và đồng bộ RDS kèm dữ liệu đánh giá mẫu. | 26/11/2026 | 26/11/2026 | [Express.js Docs](https://expressjs.com/) |
| 6 | Xử lý lỗi xác thực 403 (rotate API key) và lỗi model không khả dụng bằng cách chuyển sang gọi REST v1beta có fallback nhiều model (ưu tiên `gemini-flash-lite-latest`, commit `a330876`) rồi deploy lên EC2. | 27/11/2026 | 27/11/2026 | [Gemini REST API](https://ai.google.dev/api/generate-content) |

### Kết quả đạt được tuần 10:

* Backend Production chạy ổn định; tính năng AI Gemini trả về HTTP 200 OK (~1,2s với `gemini-flash-lite-latest`), điểm đánh giá và danh mục được tính trực tiếp từ RDS.
* Hoàn thiện tài liệu hướng dẫn TV3 chỉnh sửa giao diện 3 phân hệ và rà soát danh sách lỗi chung của nhóm.
