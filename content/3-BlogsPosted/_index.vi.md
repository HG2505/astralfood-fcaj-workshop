---
title: "Các bài blogs đã đăng"
date: 2026-11-30
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Dưới đây là 3 bài viết kỹ thuật mà nhóm dự án **AstralFood** đã tổng hợp và chia sẻ trên cộng đồng [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj) trong quá trình thiết kế, triển khai và xử lý sự cố thực tế trên hạ tầng AWS:

### [Blog 1 - FRONTEND HTTPS (CLOUDFRONT), BACKEND EC2 HTTP: BỌC HTTPS CHO API BẰNG CLOUDFRONT](3.1-Blog1/)
Bài viết chia sẻ kinh nghiệm của nhóm AstralFood khi bọc HTTPS cho Backend Node.js chạy HTTP cổng 8000 trên EC2 bằng Amazon CloudFront Custom Origin nhằm khắc phục lỗi Mixed Content mà không tốn chi phí cố định của ALB. Nội dung trình bày bộ policy chuẩn (`Managed-CachingDisabled` + `Managed-AllViewer`), 4 bẫy kỹ thuật thường gặp (mất JWT trả 401, cache nhầm API GET, lỗi CORS/502/504, mở SG `0.0.0.0/0`), cùng cách siết bảo mật bằng Managed Prefix List của CloudFront và header bí mật `X-Origin-Verify`.

- **Tác giả:** Trần Lê Gia Huy (Huy Trần) — **Link bài viết:** [AWS Study Group VN (Blog 1)](https://www.facebook.com/groups/awsstudygroupfcj/posts/2352492748849017/)

### [Blog 2 - TỪ LOCAL MOCK LÊN PRODUCTION AWS (S3 + CLOUDFRONT + WAF + SES + SQS/LAMBDA): 5 BÀI HỌC THỰC TẾ KHI LÀM NỀN TẢNG MULTI-TENANT](3.2-Blog2/)
Bài viết chia sẻ 5 bài học thực tế khi đưa nền tảng đặt đồ ăn đa cửa hàng AstralFood (React 19 + AWS) từ local mock lên môi trường Production: xử lý lỗi 403/404 và invalidation `"/*"` cho SPA trên CloudFront + S3, upload ảnh bằng S3 Presigned URL thay cho Base64, tối ưu UX trong AWS SES Sandbox, tách xuất PDF/email qua SQS + Lambda kết hợp CloudFront WAF và fallback frontend, cùng cơ chế đồng bộ 3 vai trò và hydrate Zustand auth đồng bộ khi F5.

- **Tác giả:** Hà Quang Huy (Kiro Huy) — **Link bài viết:** [AWS Study Group VN (Blog 2)](https://www.facebook.com/groups/awsstudygroupfcj/posts/2352518148846477/)

### [Blog 3 - AMAZON SQS + AWS LAMBDA + SES SANDBOX: 3 BẪY THỰC TẾ KHI LÀM LUỒNG HẬU KỲ ĐƠN HÀNG SERVERLESS VÀ CÁCH XỬ LÝ](3.3-Blog3/)
Bài viết tổng hợp 3 bẫy thực tế khi xây dựng luồng xử lý hậu kỳ đơn hàng bất đồng bộ trên AWS (`ap-southeast-1`): khắc phục cơ chế Competing Consumers khi gắn 2 Lambda vào 1 SQS queue bằng 1 Lambda hợp nhất chạy `Promise.allSettled` kết hợp `ReportBatchItemFailures`, tránh vòng lặp retry vô hạn khi SES Sandbox trả `MessageRejected`, tạo hóa đơn PDF có watermark nhẹ `6,5 KB` bằng PDFKit, mở quyền đọc S3 an toàn qua Bucket Policy trên `invoices/*` và các cấu hình Production (`VisibilityTimeout` 180s, DLQ `maxReceiveCount = 3`).

- **Tác giả:** Vũ Huy Đức (Huy Đứck) — **Link bài viết:** [AWS Study Group VN (Blog 3)](https://www.facebook.com/groups/awsstudygroupfcj/posts/2353307685434190/)
