---
title: "Chuẩn bị & Thiết lập S3"
date: 2026-12-07
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

#### 1. Điều kiện tiên quyết & Công cụ cần thiết

- Tài khoản AWS (khuyến nghị Region **Asia Pacific (Singapore) — `ap-southeast-1`**).
- Đã cài đặt cục bộ: **Node.js >= 20**, **Git**, **AWS CLI v2**, **Docker Desktop** (tùy chọn test PostgreSQL local).
- Khóa API từ **Google AI Studio** (`GEMINI_API_KEY`) cho tính năng AI Menu Copilot.

> **Cảnh báo bảo mật:** Không bao giờ đưa AWS Access Key, mật khẩu RDS, `JWT_SECRET` hoặc `GEMINI_API_KEY` vào mã nguồn hay commit lên GitHub. Luôn dùng biến môi trường trong `.env` (đã chặn bởi `.gitignore`).

#### 2. Cấu hình AWS IAM theo nguyên tắc Least Privilege

1. Mở **AWS Management Console → IAM → Account Alias**, đặt bí danh thuận tiện cho nhóm đăng nhập.
2. Tạo các IAM Group chuyên biệt theo phân hệ thay vì cấp quyền `AdministratorAccess` cho mọi thành viên:
   - `AstralFood-Frontend-Group`: Gắn `AmazonS3FullAccess` (hoặc scope đúng bucket frontend) và `CloudFrontFullAccess`.
   - `AstralFood-Serverless-Group`: Gắn `AmazonSQSFullAccess`, `AWSLambda_FullAccess`, `CloudWatchLogsFullAccess`.
3. Tạo IAM Service User cho Backend EC2 / Presigned URL với Policy thu hẹp quyền chỉ trên các bucket và queue của dự án:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ScopedMediaAndInvoicesAccess",
      "Effect": "Allow",
      "Action": ["s3:PutObject", "s3:GetObject", "s3:DeleteObject"],
      "Resource": [
        "arn:aws:s3:::astralfood-media-<ACCOUNT_ID>/*",
        "arn:aws:s3:::astralfood-invoices-<ACCOUNT_ID>/*"
      ]
    },
    {
      "Sid": "ScopedSQSAndSES",
      "Effect": "Allow",
      "Action": [
        "sqs:SendMessage",
        "ses:VerifyEmailIdentity",
        "ses:GetIdentityVerificationAttributes",
        "ses:SendEmail"
      ],
      "Resource": "*"
    }
  ]
}
```

#### 3. Tạo 3 Amazon S3 Buckets

Dùng AWS CLI (hoặc Console) tạo 3 bucket tại `ap-southeast-1`:

```bash
aws s3 mb s3://astralfood-media-<ACCOUNT_ID> --region ap-southeast-1
aws s3 mb s3://astralfood-invoices-<ACCOUNT_ID> --region ap-southeast-1
aws s3 mb s3://astralfood-frontend-<ACCOUNT_ID> --region ap-southeast-1
```

##### Bước 3.1: Cấu hình CORS cho Bucket Media (`astralfood-media-<ACCOUNT_ID>`)
Cho phép trình duyệt React gọi `PUT` trực tiếp lên **S3 Presigned URL**:

```json
[
  {
    "AllowedHeaders": ["*"],
    "AllowedMethods": ["GET", "PUT", "HEAD"],
    "AllowedOrigins": [
      "https://dl2uzojz50nh6.cloudfront.net",
      "http://localhost:5173"
    ],
    "ExposeHeaders": ["ETag"],
    "MaxAgeSeconds": 3000
  }
]
```

Áp dụng cấu hình CORS và mở Public Read cho ảnh món ăn:

```bash
aws s3api put-bucket-cors --bucket astralfood-media-<ACCOUNT_ID> --cors-configuration file://cors.json
```

##### Bước 3.2: Bucket Policy chỉ mở đọc công khai hóa đơn (`astralfood-invoices-<ACCOUNT_ID>`)
Chỉ cấp `s3:GetObject` cho thư mục `invoices/*` để khách hàng mở được hóa đơn PDF mà không lộ cấu trúc bucket:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadInvoicesOnly",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::astralfood-invoices-<ACCOUNT_ID>/invoices/*"
    }
  ]
}
```

![Danh sách 3 Amazon S3 Buckets của AstralFood tại ap-southeast-1](/images/5-Workshop/s3-buckets-console.jpg)
*Hình 5.2a: Màn hình Amazon S3 Console tại `ap-southeast-1` thể hiện các bucket `astralfood-frontend-*`, `astralfood-invoices-*` và `astralfood-media-*`.*

![Cấu hình AWS IAM Policies cho nhóm triển khai Serverless và S3](/images/5-Workshop/iam-policies-setup.png)
*Hình 5.2b: Các AWS Managed Policies phân quyền theo nhóm chức năng trên AWS IAM Console.*

![Luồng upload ảnh trực tiếp lên Amazon S3 qua Presigned URL và CORS](/images/5-Workshop/s3-presigned-url-flow.jpg)
*Hình 5.2c: Luồng trình duyệt xin S3 Presigned URL có JWT, gọi HTTP PUT trực tiếp lên Amazon S3 kèm cấu hình CORS và Content-Type.*
