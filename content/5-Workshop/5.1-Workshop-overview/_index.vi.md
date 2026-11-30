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

![Tổng quan kiến trúc hệ thống AstralFood trên AWS](/images/5-Workshop/architecture-overview.png)
*Hình 5.1: Sơ đồ kiến trúc tổng thể AstralFood từ Frontend SPA trên S3/CloudFront tới Backend EC2 + RDS và Serverless SQS/Lambda/SES.*

#### 3. Giải thích lựa chọn dịch vụ theo AWS Well-Architected

| Dịch vụ AWS | Vai trò kiến trúc | Lý do lựa chọn |
| :--- | :--- | :--- |
| **Amazon CloudFront + AWS WAF** | Edge CDN, HTTPS & Firewall cho cả Frontend lẫn Backend | Phục vụ SPA từ S3 với latency thấp tại VN, bọc HTTPS miễn phí cho EC2 Backend và bật AWS WAF (`Core protections: Enabled - Monitor mode`, Free Plan `$0/tháng`) |
| **Amazon S3 (3 Buckets)** | Lưu SPA build (`frontend`), ảnh món/quán (`media`), hóa đơn PDF (`invoices`) | Độ bền 99.999999999%, hỗ trợ Presigned PUT URL tránh nghẽn băng thông EC2 và phân tách chính sách truy cập từng bucket |
| **Default VPC & EC2 (`t3.micro`)** | Mạng Default VPC kèm Security Groups (`astralfood-ec2-sg`, `astralfood-rds-sg`) và máy chủ chạy Node.js/Express Port `8000` (PM2) | Triển khai nhanh trong phạm vi Free Tier 12 tháng, giữ kết nối pool ổn định tới RDS mà không tốn ~$32/tháng tiền NAT Gateway |
| **Amazon RDS PostgreSQL 18.3** | Cơ sở dữ liệu quan hệ 7 bảng (`db.t4g.micro`, Single-AZ, SSL) | Bảo đảm giao dịch ACID cho đơn hàng, đánh giá và ràng buộc khóa ngoại Multi-Tenant |
| **Amazon SQS + AWS Lambda** | Hàng đợi sự kiện & Serverless Worker (`Node.js 22.x`) | Giải phóng tải API khi đặt hàng; Lambda xử lý song song `Promise.allSettled` sinh PDF & gửi mail |
| **Amazon SES** | Gửi email xác thực Sandbox, Email Chào Mừng & trạng thái đơn | Tích hợp trực tiếp AWS SDK v3, chi phí cực thấp (~$0.10 / 1.000 email) |
| **AWS IAM & CloudWatch** | Phân quyền Least Privilege & giám sát log tập trung | Cô lập quyền từng thành viên nhóm và theo dõi lỗi Lambda/SQS theo thời gian thực |

#### 4. Luồng dữ liệu chính trong hệ thống

1. **Luồng đặt hàng & hậu xử lý:** `Customer (React)` → `CloudFront + WAF` → `EC2 API` → `RDS PostgreSQL (ACID)` → `SQS` → `Lambda order-processor` → song song `{S3 Invoices PDF, SES Email}`.
2. **Luồng đăng món AI & Media S3:** `Merchant` → `AI Copilot (Gemini v1beta cascade / Fallback)` → `POST /media/presigned-url` → trình duyệt `PUT` trực tiếp lên `S3 Media` → lưu metadata vào `RDS`.

#### 5. Đánh giá theo 5 Trụ cột AWS Well-Architected Framework (+ Sustainability)

| Trụ cột Well-Architected | Cách triển khai thực tế trên Production hiện tại | Lộ trình nâng cấp Production (Roadmap) |
| :--- | :--- | :--- |
| **Operational Excellence** | Quy trình Git đa nhánh (`feat/*` → Pull Request → `main`), PM2 + `systemd` tự khởi động lại Backend trên EC2, và **Amazon CloudWatch Logs** thu thập log thực thi Lambda `astralfood-order-processor` theo thời gian thực. | Tự động hóa CI/CD bằng GitHub Actions & IaC (Terraform/CDK); đặt log retention CloudWatch 14 ngày. |
| **Security** | **IAM Least Privilege** tách 2 nhóm (`AstralFood-Frontend-Group`, `AstralFood-Serverless-Group`) + Execution Role riêng cho Lambda; **AWS WAF** (`Core protections: Enabled - Monitor mode`) trên CloudFront Backend; Security Group `astralfood-rds-sg` khóa cổng `5432`; kết nối RDS bắt buộc SSL (`sslmode=require`); `bcrypt` + JWT + RBAC 3 vai trò + `assertStoreOwnership` cô lập Multi-Tenant. | Chuyển RDS/EC2 vào Private Subnet sau ALB + ACM; bổ sung header `X-Origin-Verify` kiểm tra chéo CloudFront → EC2. |
| **Reliability** | Giao dịch đặt hàng nguyên tử (**ACID Transaction**) trên RDS PostgreSQL; **Amazon SQS** (`astralfood-orders-queue`) đệm sự kiện đơn hàng; Lambda dùng `Promise.allSettled` + `ReportBatchItemFailures` (`BatchSize = 10`) và bắt riêng `MessageRejected` từ SES Sandbox để không mất hóa đơn PDF; Gemini AI có **Model Cascade + Smart Fallback**. | Bổ sung **SQS Dead-Letter Queue (`astralfood-orders-dlq`, `maxReceiveCount = 3`)**, đặt `VisibilityTimeout = 180s`, và bật RDS Multi-AZ. |
| **Performance Efficiency** | **Amazon CloudFront CDN** phục vụ React SPA với độ trễ thấp tại Việt Nam; **S3 Presigned PUT URL** (hết hạn 300s) cho phép trình duyệt tải ảnh thẳng lên S3 không qua băng thông EC2; tách hậu xử lý PDF/Email khỏi luồng HTTP đồng bộ. | Chuyển cơ chế cập nhật đơn từ polling sang WebSocket / AppSync và bổ sung Redis (ElastiCache) khi tải cao. |
| **Cost Optimization** | Tận dụng **AWS Free Tier** (`t3.micro`, Single-AZ `db.t4g.micro`), dùng **CloudFront Free Plan + WAF (`$0/tháng`)** thay cho ALB (~`$18.40/tháng`), giữ Default VPC thay NAT Gateway (~`$32/tháng`), và dùng Lambda + SQS trả tiền theo lượt chạy. | Bật S3 Lifecycle Policy cho hóa đơn PDF (90 ngày Standard-IA / 365 ngày Glacier) và đặt AWS Budgets Alert (`$5` / `$10`). |
| **Sustainability** *(Checklist)* | Dùng `db.t4g.micro` (kiến trúc **AWS Graviton ARM** tiết kiệm năng lượng), hợp nhất 2 worker thành 1 Lambda gọn nhẹ với thư viện `pdfkit` (`~6.5 KB/PDF`, không dùng Chromium/Puppeteer) và bật CloudFront edge caching giảm truyền tải lặp lại. | Áp dụng lịch tự động tắt/bật môi trường dev ngoài giờ hành chính. |

#### 6. Ước tính & Tối ưu chi phí (Cost Estimation & Cost Optimization — AWS Pricing Calculator `ap-southeast-1`)

Bảng dự toán dưới đây lập trên **AWS Pricing Calculator** tại Region **Asia Pacific (Singapore — `ap-southeast-1`)** cho lưu lượng vận hành thử nghiệm & demo (~10.000 lượt truy cập và ~1.000 đơn hàng/tháng):

| STT | Dịch vụ AWS | Thông số cấu hình dự toán | Chi phí Free Tier / Thực tế (USD/tháng) | Chi phí sau Free Tier (USD/tháng) |
| :-: | :--- | :--- | :---: | :---: |
| 1 | **Amazon EC2** | 1 instance `t3.micro` (Linux, 730 giờ/tháng, 20 GB EBS gp3) | **$0.00** *(Free Tier 12 tháng đầu)* | ~$9.50 |
| 2 | **Amazon RDS (PostgreSQL)** | 1 instance `db.t4g.micro`, Single-AZ, 20 GB gp2 storage | **$0.00** *(Free Tier 12 tháng đầu)* | ~$14.20 |
| 3 | **Amazon S3 (3 Buckets)** | ~1 GB media, PDF & SPA build; ~20.000 GET, ~2.000 PUT | **$0.00** *(Free Tier 5 GB)* | ~$0.15 |
| 4 | **Amazon CloudFront + WAF** | 2 distributions (Frontend & Backend), Free Plan (`$0`), < 10 GB egress | **$0.00** *(Free Plan / 1 TB Free Tier)* | **$0.00** *(Free Plan)* |
| 5 | **Amazon SQS** | Standard Queue `astralfood-orders-queue`, ~5.000 requests/tháng | **$0.00** *(1 triệu req miễn phí/tháng)* | **$0.00** |
| 6 | **AWS Lambda** | `astralfood-order-processor` (`Node.js 22.x`, 256 MB RAM, ~2.000 invocations) | **$0.00** *(1 triệu req miễn phí/tháng)* | **$0.00** |
| 7 | **Amazon SES** | ~2.000 email giao dịch / tháng | **~$0.00 – $0.20** | ~$0.20 |
| 8 | **Amazon CloudWatch** | Basic metrics + ~0.5 GB Lambda logs/tháng | **$0.00** *(5 GB Free Tier)* | ~$0.25 |
| | **Tổng cộng** | **Tổng chi phí vận hành hạ tầng dự kiến** | **~$0.00 – $0.20 / tháng** (~$2.40 / năm) | **~$24.30 / tháng** |

##### 4 Chiến lược tối ưu chi phí đã áp dụng
1. **CloudFront Free Plan + WAF thay cho ALB:** Bọc HTTPS cho EC2 Backend qua CloudFront Custom Origin với `$0` phí cố định thay vì dựng ALB (~`$18.40/tháng` + phí domain ACM).
2. **Default VPC + Single-AZ thay cho Multi-AZ & NAT Gateway:** Tiết kiệm ~`$32/tháng` phí NAT Gateway cố định và giữ RDS trong hạn mức `db.t4g.micro` Free Tier.
3. **Serverless Pay-as-you-go & S3 Presigned URL:** Tách xử lý PDF/Email sang Lambda + SQS (chỉ tính tiền khi có đơn) và để trình duyệt upload ảnh thẳng lên S3 thay vì ngốn RAM/CPU của EC2.
4. **Giám sát ngân sách chủ động:** Theo dõi chi phí theo từng dịch vụ trên **AWS Cost Explorer** và thiết lập hướng dẫn dọn dẹp tài nguyên triệt để tại [Mục 5.6 Clean-up](../5.6-cleanup/).
