---
title: "Worklog Tuần 5"
date: 2026-10-19
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5 (19/10/2026 – 23/10/2026):

* Triển khai đầy đủ API cho các phân hệ Stores, Categories, Products, Media Presigned URL, AI và Admin.
* Xây dựng tầng Serializer xử lý đồng thời sự khác biệt quy ước đặt tên giữa Prisma và React Frontend.

### Các công việc đã triển khai trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Xây dựng `backend/src/utils/serializer.ts` chuẩn hóa song song cả camelCase lẫn snake_case cho User, Store, Category, Product và Order. | 19/10/2026 | 19/10/2026 | [MDN JSON](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON) |
| 3 | Phát triển `stores.routes.ts`: danh sách quán công khai, chi tiết thực đơn quán, CRUD danh mục món và CRUD món ăn (kèm alias `/categories`). | 20/10/2026 | 20/10/2026 | [Express Routing](https://expressjs.com/en/guide/routing.html) |
| 4 | Phát triển `media.routes.ts` và `s3Service.ts` dùng `@aws-sdk/s3-request-presigner` cấp S3 Presigned PUT URL có thời hạn 300s để upload ảnh trực tiếp từ browser. | 21/10/2026 | 21/10/2026 | [S3 Presigned URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html) |
| 5 | Tích hợp bản đầu Gemini API (`aiService.ts` + `ai.routes.ts`) và xây dựng `admin.routes.ts` (`GET /users`, `GET /stores`, `PATCH /stores/:id/status`). | 22/10/2026 | 22/10/2026 | [Gemini API Docs](https://ai.google.dev/gemini-api/docs) |
| 6 | Kiểm thử toàn bộ 20 Backend Core APIs khớp API contract và yêu cầu tích hợp với TV3, review và tạo Pull Request #2, #6 hợp nhất vào `main`. | 23/10/2026 | 23/10/2026 | [GitHub Repo](https://github.com/KiroYHR/astral-food) |

### Kết quả đạt được tuần 5:

* Hoàn tất 20 API Backend Core chạy ổn định, tương thích với giao diện React của TV3 qua `serializer.ts`.
* Hoàn thiện luồng upload ảnh trực tiếp lên S3 không đi qua máy chủ Node.js (giảm tải băng thông cho backend).
