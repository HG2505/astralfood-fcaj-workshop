---
title: "Tổng quan kiến trúc"
date: 2026-12-07
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

#### 1. Bài toán thực tế & Mục tiêu Workshop

Khi xây dựng một nền tảng đặt đồ ăn đa cửa hàng cho các quán ăn vừa và nhỏ, hệ thống cần giải quyết đồng thời bốn yêu cầu kỹ thuật:
1. **Tính toàn vẹn giao dịch (ACID):** Kiểm tra đúng giá món ăn tại database, áp mã giảm giá và tạo đơn hàng nguyên tử trên PostgreSQL.
2. **Tách rời xử lý bất đồng bộ (Decoupling):** Tác vụ sinh hóa đơn PDF và gửi email thông báo không được phép làm chậm phản hồi API đặt hàng.
3. **Bảo mật đa vai trò & Multi-Tenant:** Tách chặt quyền truy cập cho 3 cổng (`CUSTOMER`, `MERCHANT`, `ADMIN`), khóa quyền chỉnh sửa thực đơn cho đến khi Admin duyệt quán mới, và cho phép trình duyệt upload ảnh thẳng lên S3.
4. **Tối ưu chi phí Cloud:** Tận dụng tối đa AWS Free Tier (`t3.micro`, `db.t4g.micro` Single-AZ, CloudFront Free Plan + WAF, SQS/Lambda trả phí theo lượt chạy).

#### 2. Kiến trúc tổng thể trên AWS (`ap-southeast-1`)

![Tổng quan kiến trúc hệ thống AstralFood trên AWS](/images/5-Workshop/architecture-overview.jpg)
*Hình 5.1: Sơ đồ kiến trúc tổng thể AstralFood từ Frontend SPA trên S3/CloudFront tới Backend EC2 + RDS và Serverless SQS/Lambda/SES.*

#### 3. Giải thích lựa chọn dịch vụ theo AWS Well-Architected

| Dịch vụ AWS | Vai trò kiến trúc | Lý do lựa chọn |
| :--- | :--- | :--- |
| **Amazon CloudFront + AWS WAF** | Edge CDN, HTTPS & Firewall cho cả Frontend lẫn Backend | Phục vụ SPA từ S3 với latency thấp tại VN, bọc HTTPS miễn phí cho EC2 Backend và lọc request độc hại tại tầng biên |
| **Amazon S3 (3 Buckets)** | Lưu SPA build (`frontend`), ảnh món/quán (`media`), hóa đơn PDF (`invoices`) | Độ bền 99.999999999%, hỗ trợ Presigned PUT URL tránh nghẽn băng thông EC2 và phân tách chính sách truy cập từng bucket |
| **Amazon VPC & EC2 (`t3.micro`)** | Mạng cô lập và máy chủ chạy Node.js/Express Port `8000` (PM2) | Triển khai nhanh, dễ giữ kết nối pool tới RDS, nằm trong AWS Free Tier 12 tháng |
| **Amazon RDS PostgreSQL 18.3** | Cơ sở dữ liệu quan hệ 7 bảng (`db.t4g.micro`, Single-AZ, SSL) | Bảo đảm giao dịch ACID cho đơn hàng, đánh giá và ràng buộc khóa ngoại Multi-Tenant |
| **Amazon SQS + AWS Lambda** | Hàng đợi sự kiện & Serverless Worker (`Node.js 22.x`) | Giải phóng tải API khi đặt hàng; Lambda xử lý song song `Promise.allSettled` sinh PDF & gửi mail |
| **Amazon SES** | Gửi email xác thực Sandbox, Email Chào Mừng & trạng thái đơn | Tích hợp trực tiếp AWS SDK v3, chi phí cực thấp (~$0.10 / 1.000 email) |
| **AWS IAM & CloudWatch** | Phân quyền Least Privilege & giám sát log tập trung | Cô lập quyền từng thành viên nhóm và theo dõi lỗi Lambda/SQS theo thời gian thực |

#### 4. Luồng dữ liệu chính trong hệ thống

1. **Luồng đặt hàng & hậu xử lý:** `Customer (React)` → `CloudFront + WAF` → `EC2 API` → `RDS PostgreSQL (ACID)` → `SQS` → `Lambda order-processor` → song song `{S3 Invoices PDF, SES Email}`.
2. **Luồng đăng món AI & Media S3:** `Merchant` → `AI Copilot (Gemini v1beta cascade / Fallback)` → `POST /media/presigned-url` → trình duyệt `PUT` trực tiếp lên `S3 Media` → lưu metadata vào `RDS`.
