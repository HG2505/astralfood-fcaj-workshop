---
title: "Bản đề xuất"
date: 2026-10-09
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# AstralFood — Nền tảng Đặt Đồ Ăn Đa Kênh tích hợp AI & Hạ tầng Đám mây AWS

### 1. Tóm tắt điều hành (Executive Summary)

**AstralFood** là nền tảng thương mại điện tử ẩm thực đa cửa hàng (**Multi-Tenant Food Ordering Platform**) phục vụ đồng thời ba nhóm người dùng: **Khách hàng (`CUSTOMER`)**, **Chủ cửa hàng (`MERCHANT`)** và **Quản trị viên (`ADMIN`)** tại khu vực TP. Hồ Chí Minh. Hệ thống được triển khai hoàn chỉnh trên **Amazon Web Services (Region `ap-southeast-1` — Singapore)** với kiến trúc kết hợp giữa máy chủ API lõi (**Amazon EC2 + Amazon RDS PostgreSQL**) và đường ống xử lý đơn hàng bất đồng bộ **Serverless (Amazon SQS → AWS Lambda → Amazon S3 PDF & Amazon SES)**, tích hợp trợ lý tạo nội dung thực đơn bằng **Google Gemini AI**.

- **Cổng Frontend Production (CloudFront + S3):** `https://dl2uzojz50nh6.cloudfront.net`
- **Cổng Backend API Production (CloudFront + AWS WAF + EC2):** `https://d2mihrc22u6swg.cloudfront.net/api/v1`
- **Video Demo End-to-End:** `https://huyduck2005.github.io/fcaj-internship-report/videos/AstralFood_Live_Demo_VuHuyDuc.mp4`
- **Mã nguồn dự án (GitHub):** `https://github.com/KiroYHR/astral-food`

---

### 2. Tuyên bố vấn đề (Problem Statement)

#### Hiện trạng & Vấn đề cần giải quyết
1. **Chi phí vận hành và chiết khấu cao:** Nhiều quán ăn vừa và nhỏ phụ thuộc vào các nền tảng giao đồ ăn truyền thống có mức chiết khấu 20%–30% mỗi đơn, thiếu công cụ quản lý thực đơn và doanh thu độc lập.
2. **Thao tác thủ công, dễ sai sót:** Quản lý thực đơn thủ công (viết mô tả món, phân loại danh mục, quản lý trạng thái hết món, tổng hợp đơn hàng) mất nhiều thời gian và dễ sót đơn vào giờ cao điểm.
3. **Điểm nghẽn hiệu năng khi xử lý đồng bộ:** Nếu API đặt hàng vừa thực hiện transaction cơ sở dữ liệu, vừa dựng file hóa đơn PDF và gửi email xác nhận đồng bộ trong một request, thời gian phản hồi sẽ tăng vọt và dễ lỗi khi lưu lượng tăng đột biến.
4. **Rủi ro bảo mật dữ liệu Multi-Tenant:** Nhiều hệ thống thiếu cô lập quyền sở hữu giữa các chủ quán, thiếu quy trình phê duyệt quán mới trước khi mở bán hoặc lưu ảnh nặng dạng Base64 qua server gây quá tải băng thông.

#### Giải pháp & Lợi ích kỳ vọng
- Tách rời hoàn toàn luồng đặt món (**ACID trên Amazon RDS**) và luồng hậu xử lý (**Serverless SQS + AWS Lambda**) để API phản hồi tức thì dưới vài trăm mili-giây.
- Đẩy toàn bộ tải tĩnh React SPA và media hình ảnh ra **Amazon S3 + Amazon CloudFront CDN** kết hợp **Presigned URL**, giảm tải tối đa cho **Amazon EC2 `t3.micro`**.
- Tích hợp **Google Gemini AI (`v1beta` cascade + Smart Fallback)** giúp chủ quán tạo mô tả món, hashtags SEO và khoảng giá gợi ý chỉ với một lần bấm.

---

### 3. Giải pháp đề xuất & Kiến trúc AWS (Proposed Solution)

#### Sơ đồ Kiến trúc Hệ thống
![Kiến trúc hệ thống AstralFood Multi-Tenant trên AWS](/images/2-Proposal/astralfood-aws-architecture.png)
*Hình 1: Kiến trúc tổng thể 3 tầng của nền tảng AstralFood trên AWS (`ap-southeast-1`) kết hợp S3 + CloudFront + WAF, EC2 + RDS PostgreSQL và đường ống bất đồng bộ SQS + Lambda + SES.*

#### 11 Dịch vụ AWS được triển khai thực tế trên Production

| Nhóm dịch vụ | Dịch vụ AWS | Cấu hình & Vai trò trong AstralFood |
| :--- | :--- | :--- |
| **Compute** | **Amazon EC2** | `t3.micro` (Ubuntu Linux) chạy Node.js/Express TypeScript API cổng `8000` qua PM2 + systemd |
| **Compute (Serverless)** | **AWS Lambda** | Function `astralfood-order-processor` (`Node.js 22.x`, 256 MB, Timeout 30s) tiêu thụ SQS (`BatchSize = 10`, `ReportBatchItemFailures`), chạy song song `Promise.allSettled` |
| **Database** | **Amazon RDS** | PostgreSQL 18.3 (`db.t4g.micro`, Single-AZ, SSL `sslmode=require`) lưu 7 bảng quan hệ |
| **Storage** | **Amazon S3 (3 Buckets)** | `astralfood-frontend-*` (SPA Hosting), `astralfood-media-*` (Ảnh quán/món + CORS), `astralfood-invoices-*` (PDF VAT) |
| **Networking & CDN** | **Amazon VPC & CloudFront** | Default VPC kèm Security Groups (`astralfood-ec2-sg`, `astralfood-rds-sg`, SSL `sslmode=require`); 2 CloudFront distributions bọc HTTPS toàn bộ Frontend & Backend API |
| **Security** | **AWS IAM & AWS WAF** | IAM Least Privilege (`Frontend-Group`, `Serverless-Group`) & AWS WAF (`Core protections: Enabled - Monitor mode`, CloudFront Free Plan `$0/tháng`) |
| **Integration & Email** | **Amazon SQS & Amazon SES** | Hàng đợi `astralfood-orders-queue` tách tải bất đồng bộ; SES xác thực email user, gửi Welcome Mail & thông báo đơn |
| **Observability** | **Amazon CloudWatch** | Thu thập log thực thi Lambda Worker, theo dõi lỗi SES Sandbox và kiểm tra trạng thái vận hành |

#### Tuân thủ AWS Well-Architected Framework
- **Operational Excellence:** Phân tách mã nguồn đa nhánh Git + PR review; PM2 tự phục hồi trên EC2; CloudWatch Logs theo dõi pipeline Serverless.
- **Security:** IAM Least Privilege cho từng vai trò nhóm; Security Group khép kín cổng RDS `5432`; mật khẩu `bcrypt` + JWT + RBAC 3 vai trò; `assertStoreOwnership` cô lập Multi-Tenant; không lưu credentials trong Git.
- **Reliability:** Giao dịch đặt hàng ACID trên RDS; Amazon SQS buffer chống mất sự kiện đơn hàng; `Promise.allSettled` trong Lambda cô lập lỗi SES Sandbox (`MessageRejected`) không làm hỏng việc xuất hóa đơn PDF; AI Copilot có multi-model cascade + fallback.
- **Performance Efficiency:** CloudFront Edge Caching cho SPA/API; S3 Presigned PUT URL để trình duyệt upload ảnh thẳng lên S3 không qua EC2.
- **Cost Optimization:** Tận dụng tối đa AWS Free Tier (`t3.micro`, `db.t4g.micro` Single-AZ, CloudFront Free Plan + WAF Free, SQS/Lambda trả tiền theo lượt thực thi).

---

### 4. Luồng hoạt động Đầu – Cuối (End-to-End Workflows)

1. **Luồng Đặt hàng & Hậu xử lý Serverless:**
   Khách hàng duyệt quán và món ăn từ giao diện React (`CloudFront + S3`) → gửi `POST /api/v1/orders` kèm JWT qua `CloudFront + WAF` tới `EC2` → Backend xác thực giá món & voucher `FREESHIP`, thực thi **ACID Transaction** lưu vào `RDS PostgreSQL` → đẩy sự kiện `ORDER_CREATED` sang `Amazon SQS` và trả HTTP `201` ngay cho Khách → `AWS Lambda` nhận sự kiện chạy song song gửi email xác nhận qua `Amazon SES`. Khi Chủ quán cập nhật trạng thái sang `COMPLETED`, SQS kích hoạt Lambda sinh **hóa đơn điện tử PDF** (`pdfkit`) lưu lên `S3 Invoices` và gửi kèm email hoàn tất; sau đó Khách hàng có thể gửi **đánh giá 1–5 sao** (`POST /api/v1/orders/:id/review`) để hệ thống cập nhật điểm trung bình thật cho quán.
2. **Luồng Đăng ký Chủ quán, Admin Kiểm duyệt & Tạo Thực đơn AI/S3:**
   Người dùng đăng ký (`POST /api/v1/auth/register`) → Backend tự gửi link verify `AWS SES` và gửi Email Chào Mừng khi xác thực xong → Chủ quán tạo cửa hàng kèm danh mục kinh doanh (`categoryTag`) với trạng thái chờ duyệt (`isActive = false`) → Quản trị viên (`ADMIN`) thẩm định, phê duyệt hoặc từ chối (`PATCH /admin/stores/:id/status` hoặc `DELETE /admin/stores/:id/reject`) → Sau khi được duyệt, Chủ quán dùng **AI Menu Copilot** (`POST /api/v1/ai/generate-description`) tạo mô tả tiếng Việt, hashtags SEO, gợi ý giá, xin **S3 Presigned URL** (`POST /api/v1/media/presigned-url`) upload ảnh thẳng lên `S3 Media` và mở bán thực đơn.

---

### 5. Triển khai kỹ thuật & Lộ trình 12 tuần

- **Giai đoạn 1 (Tuần 1–3 — 21/09 đến 09/10/2026):** Nghiên cứu AWS, chốt bài toán AstralFood, thiết kế Kiến trúc Cloud, ERD 7 bảng, UML và API Contract.
- **Giai đoạn 2 (Tuần 4–6 — 12/10 đến 30/10/2026):** Thiết lập AWS IAM, RDS, EC2 + PM2, S3, SQS; xây dựng 20 Backend Core APIs, `serializer.ts` và `seed.ts` (6 quán TP.HCM, 25 món, 31 ảnh S3).
- **Giai đoạn 3 (Tuần 7–9 — 02/11 đến 20/11/2026):** Cấu hình CloudFront + WAF, Auth RBAC JWT/bcrypt, Lambda `order-processor`, SES Auto-Verify, Multi-Tenant isolation và quy trình Admin duyệt quán.
- **Giai đoạn 4 (Tuần 10–12 — 23/11 đến 18/12/2026):** Live Chrome QA, nâng cấp Review sao thật, CRUD danh mục, Admin List Menu, Gemini `v1beta` cascade, kiểm thử End-to-End và hoàn thiện hồ sơ Workshop.

---

### 6. Dự toán & Tối ưu chi phí (Cost Estimation & Optimization)

Bảng dự toán dưới đây được tính bằng **AWS Pricing Calculator** tại Region **Asia Pacific (Singapore — `ap-southeast-1`)** cho tải vận hành thử nghiệm & demo thực tế (~10.000 lượt truy cập và ~1.000 đơn hàng/tháng):

| STT | Dịch vụ AWS | Thông số cấu hình dự toán | Chi phí Free Tier / Thực tế (USD/tháng) | Chi phí niêm yết sau Free Tier (USD/tháng) |
| :-: | :--- | :--- | :---: | :---: |
| 1 | **Amazon EC2** | 1 instance `t3.micro` (Linux, 730 giờ/tháng, 20 GB EBS gp3) | **$0.00** *(Free Tier 12 tháng đầu)* | ~$9.50 |
| 2 | **Amazon RDS (PostgreSQL)** | 1 instance `db.t4g.micro`, Single-AZ, 20 GB gp2 storage | **$0.00** *(Free Tier 12 tháng đầu)* | ~$14.20 |
| 3 | **Amazon S3 (3 Buckets)** | Lưu trữ ~1 GB ảnh, PDF & frontend build; ~20.000 GET, ~2.000 PUT | **$0.00** *(Free Tier 5 GB)* | ~$0.15 |
| 4 | **Amazon CloudFront + WAF** | 2 distributions (Frontend & Backend), Free Plan (`$0`), < 10 GB egress | **$0.00** *(Free Plan / 1 TB Free Tier)* | **$0.00** *(Free Plan)* |
| 5 | **Amazon SQS** | Standard Queue, ~5.000 requests/tháng | **$0.00** *(1 triệu req miễn phí/tháng)* | **$0.00** |
| 6 | **AWS Lambda** | `Node.js 22.x`, 256 MB RAM, ~2.000 invocations/tháng (~500ms/lần) | **$0.00** *(1 triệu req miễn phí/tháng)* | **$0.00** |
| 7 | **Amazon SES** | Gửi ~2.000 email giao dịch từ ứng dụng chạy trên EC2/Lambda | **~$0.00 – $0.20** | ~$0.20 |
| 8 | **Amazon CloudWatch** | Basic metrics + ~0.5 GB Lambda logs/tháng | **$0.00** *(5 GB Free Tier)* | ~$0.25 |
| | **Tổng cộng** | **Tổng chi phí vận hành hạ tầng dự kiến** | **~$0.00 – $0.20 / tháng** (~$2.40 / 12 tháng) | **~$24.30 / tháng** |

#### Chiến lược tối ưu chi phí (Cost Optimization)
1. Chọn Single-AZ (`db.t4g.micro`) và `t3.micro` cho giai đoạn MVP/thực tập thay vì Multi-AZ hay NAT Gateway (tránh phát sinh ~$32/tháng tiền NAT Gateway).
2. Sử dụng **CloudFront Free Plan + WAF** để bọc HTTPS cho cả Frontend S3 và Backend EC2 với chi phí $0.
3. Dùng **S3 Presigned URL** để upload ảnh trực tiếp từ client và xử lý bất đồng bộ qua **Lambda + SQS** theo đúng nhu cầu sử dụng (*Pay-as-you-go*).

---

### 7. Đánh giá rủi ro & Phương án giảm thiểu (Risk Matrix & Mitigation)

| Rủi ro | Xác suất | Mức ảnh hưởng | Phương án giảm thiểu đã triển khai |
| :--- | :---: | :---: | :--- |
| **AWS SES Sandbox từ chối email chưa xác thực (`MessageRejected`)** | Cao | Trung bình | Tự động kích hoạt verify SES khi đăng ký; bọc `Promise.allSettled` trong Lambda để cô lập lỗi SES không làm treo SQS retry hay hỏng tạo PDF |
| **Lỗi / Gián đoạn API Gemini AI bên ngoài (`403`, `404`, `503`)** | Trung bình | Thấp | Áp dụng cơ chế **Model Cascade** (`gemini-flash-lite-latest` → `gemini-flash-latest`) kèm **Smart Fallback tiếng Việt** không làm gián đoạn trải nghiệm Chủ quán |
| **Rò rỉ khóa bảo mật hoặc vượt ngân sách Cloud** | Thấp | Cao | Áp quyền IAM *Least Privilege*, chặn `.env` trên `.gitignore`, theo dõi sát **AWS Cost Explorer** & đặt cảnh báo Billing |
| **Chủ quán truy cập chéo dữ liệu hoặc mở quán spam** | Thấp | Cao | Kiểm tra RBAC JWT trên mọi route, khóa `assertStoreOwnership` và bắt buộc Admin phê duyệt (`isActive`) trước khi thêm món |

---

### 8. Kết quả kỳ vọng & Định hướng mở rộng

- **Kết quả đạt được:** Hệ thống **AstralFood** đã vận hành ổn định trên Production CloudFront (Frontend & Backend), đáp ứng đầy đủ nghiệp vụ 3 vai trò, giao dịch ACID, hóa đơn PDF S3, email SES, đánh giá sao thực tế và AI Copilot hỗ trợ chủ quán.
- **Định hướng mở rộng:** Nâng cấp sang thanh toán trực tuyến (VNPay/MoMo webhook), bổ sung phân hệ Shipper theo dõi bản đồ thời gian thực, xin chuyển **Amazon SES Production Access**, thay polling bằng **WebSocket**, và tự động hóa triển khai qua **GitHub Actions CI/CD + Terraform/CDK**.
