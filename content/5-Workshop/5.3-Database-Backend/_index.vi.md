---
title: "VPC, RDS, EC2 & CloudFront WAF"
date: 2026-12-07
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

#### 1. Thiết lập VPC Security Groups & Amazon RDS PostgreSQL

1. Tạo Security Group **`astralfood-ec2-sg`**: mở Inbound TCP **`8000`** (Backend API) cho CloudFront/kiểm thử và TCP **`22`** giới hạn IP quản trị.
2. Tạo Security Group **`astralfood-rds-sg`**: mở Inbound TCP **`5432`** (PostgreSQL) **chỉ cho phép nguồn từ `astralfood-ec2-sg`** (và IP admin khi chạy migrate/seed từ máy trạm).
3. Khởi tạo **Amazon RDS PostgreSQL 18.3**:
   - DB Identifier: `astralfood-db` | Engine: PostgreSQL 18.3
   - Instance class: **`db.t4g.micro`** (Free Tier) | Deployment: **Single-AZ**
   - DB name: `astralfood_db` | Kết nối bắt buộc SSL (`sslmode=require`).

#### 2. Cấu trúc Database 7 bảng & Đồng bộ Prisma lên RDS

File `backend/prisma/schema.prisma` mô hình hóa 7 bảng chuẩn quan hệ (**ACID**):
- `users`: Tài khoản `CUSTOMER | MERCHANT | ADMIN`, mật khẩu băm `bcrypt`.
- `stores`: Thông tin quán ăn, `category_tag`, `rating` mặc định `0` (tính trung bình từ đánh giá thật), `is_active` (mặc định `false` chờ Admin duyệt).
- `categories` & `products`: Danh mục thực đơn và món ăn kèm `is_available`.
- `orders` & `order_items`: Đơn hàng, voucher, `invoice_s3_url`, chi tiết số lượng & đơn giá chốt tại thời điểm đặt.
- `reviews`: Khóa ngoại duy nhất `order_id` (`@unique`) bảo đảm mỗi đơn `COMPLETED` chỉ được chấm 1 lần (`1–5` sao).

Clone mã nguồn và đồng bộ lược đồ + dữ liệu mẫu TP.HCM thật (6 quán, 25 món, 31 ảnh upload tự động lên S3):

```bash
git clone https://github.com/KiroYHR/astral-food.git
cd astral-food/backend
npm install
```

Tạo `backend/.env` từ `.env.example` (thay bằng giá trị thật của bạn):

```env
PORT=8000
NODE_ENV=production
API_PREFIX=/api/v1
JWT_SECRET=<YOUR_STRONG_JWT_SECRET>
JWT_EXPIRES_IN=7d
DATABASE_URL="postgresql://astralfood_admin:<DB_PASSWORD>@<RDS_ENDPOINT>:5432/astralfood_db?schema=public&sslmode=require"
AWS_REGION=ap-southeast-1
AWS_ACCESS_KEY_ID=<YOUR_AWS_ACCESS_KEY>
AWS_SECRET_ACCESS_KEY=<YOUR_AWS_SECRET_KEY>
S3_BUCKET_MEDIA=astralfood-media-<ACCOUNT_ID>
SQS_ORDER_QUEUE_URL=https://sqs.ap-southeast-1.amazonaws.com/<ACCOUNT_ID>/astralfood-orders-queue
GEMINI_API_KEY=<YOUR_GEMINI_API_KEY>
```

Đẩy schema lên RDS, sinh Prisma Client và chạy `seed.ts`:

```bash
npx prisma db push
npx prisma generate
npm run build
npm run seed
```

#### 3. Triển khai Backend trên Amazon EC2 (`t3.micro`) với PM2

1. Khởi tạo **Amazon EC2** Ubuntu (`t3.micro`, gắn `astralfood-ec2-sg`).
2. Cài đặt Node.js 20+ và **PM2** giữ process chạy nền 24/7:

```bash
npm install -g pm2
cd ~/astral-food/backend
npx prisma generate && npm run build
pm2 start dist/server.js --name astralfood-backend
pm2 startup systemd
pm2 save
```

#### 4. Bọc HTTPS & Tường lửa biên bằng CloudFront + AWS WAF

Vì EC2 Backend lắng nghe HTTP trên cổng `8000` còn Frontend chạy HTTPS, nếu gọi thẳng HTTP sẽ bị trình duyệt chặn **Mixed Content**. Ta cấu hình **Amazon CloudFront (`astralfood-backend-cdn`)**:
1. **Origin domain:** DNS công khai của EC2, Protocol **HTTP only**, HTTP Port **`8000`**.
2. **Default cache behavior:** Allowed HTTP methods **`GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE`**; Cache policy **`CachingDisabled`**; Origin request policy **`AllViewer`** (giữ nguyên header `Authorization` JWT và query params).
3. **Security (WAF):** Bật **AWS WAF Core Rule Set (Free Plan)** ngay trên màn hình tạo CloudFront để chống SQLi/XSS phổ biến mà không tốn thêm chi phí.

![Cấu hình Amazon RDS PostgreSQL Connectivity & Security](/images/5-Workshop/rds-postgresql-console.png)
*Hình 5.3a: Màn hình Amazon RDS Console (`astralfood-db`) thể hiện Endpoint, Port `5432`, VPC và Security Group `astralfood-rds-sg`.*

![Cấu hình CloudFront Custom Origin HTTP Port 8000 trỏ về EC2](/images/5-Workshop/cloudfront-backend-origin.png)
*Hình 5.3b: Cấu hình Custom Origin trên Amazon CloudFront (`astralfood-backend-cdn`) trỏ về EC2 Public DNS qua HTTP Port `8000`.*

![Sơ đồ kiến trúc bọc HTTPS cho Backend EC2 bằng Amazon CloudFront và WAF](/images/5-Workshop/cloudfront-waf-ec2-architecture.png)
*Hình 5.3c: Kiến trúc bọc HTTPS & bảo vệ tầng biên cho EC2 Backend bằng Amazon CloudFront Custom Origin + AWS WAF.*
