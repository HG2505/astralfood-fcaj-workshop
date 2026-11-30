---
title: "Dọn dẹp tài nguyên"
date: 2026-12-07
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

Sau khi hoàn tất kiểm thử và bảo vệ dự án, bạn cần thực hiện đúng thứ tự dọn dẹp tài nguyên AWS dưới đây để tránh phát sinh chi phí ngoài ý muốn (đặc biệt sau khi hết thời hạn Free Tier 12 tháng):

#### 1. Vô hiệu hóa và Xóa Amazon CloudFront + AWS WAF
1. Mở **Amazon CloudFront → Distributions** cho cả Frontend và Backend (`astralfood-backend-cdn`).
2. Chọn từng distribution → bấm **Disable** → đợi trạng thái chuyển sang **Disabled**, sau đó bấm **Delete**.
3. Mở **AWS WAF & Shield → Web ACLs** (Region Global/CloudFront) và xóa Web ACL gắn với CloudFront nếu không dùng nữa.

#### 2. Làm rỗng (Empty) và Xóa 3 Amazon S3 Buckets
S3 không cho phép xóa bucket khi vẫn còn file bên trong. Chạy lệnh sau để xóa toàn bộ object rồi xóa bucket:

```bash
aws s3 rb s3://astralfood-frontend-<ACCOUNT_ID> --force
aws s3 rb s3://astralfood-media-<ACCOUNT_ID> --force
aws s3 rb s3://astralfood-invoices-<ACCOUNT_ID> --force
```

#### 3. Xóa AWS Lambda, SQS Queue & CloudWatch Log Groups
1. Mở **AWS Lambda → Functions → `astralfood-order-processor`**: xóa Event Source Mapping tới SQS, sau đó chọn **Actions → Delete function**.
2. Xóa hàng đợi SQS:
   ```bash
   aws sqs delete-queue --queue-url https://sqs.ap-southeast-1.amazonaws.com/<ACCOUNT_ID>/astralfood-orders-queue
   ```
3. Mở **CloudWatch → Log groups**, xóa `/aws/lambda/astralfood-order-processor` để tránh tích lũy phí lưu trữ log.

#### 4. Dừng & Xóa Amazon EC2 + Amazon RDS + Security Groups
1. **Amazon EC2:** Chọn `astralfood-backend-ec2` → **Instance state → Terminate instance** (kiểm tra đảm bảo EBS volume được xóa theo).
2. **Amazon RDS:** Chọn `astralfood-db` → **Actions → Delete** (chọn bỏ qua tạo final snapshot nếu chỉ là môi trường lab để không tốn phí snapshot kéo dài).
3. **VPC Security Groups:** Sau khi EC2 và RDS đã Terminate/Delete hoàn toàn, xóa `astralfood-rds-sg` trước rồi xóa `astralfood-ec2-sg`.

#### 5. Thu hồi Amazon SES Identities & AWS IAM Users/Groups
- Xóa các IAM User, Access Key và IAM Group tạm phục vụ dự án trong **IAM Console**.
- Mở **AWS Billing and Cost Management → Cost Explorer** kiểm tra lần cuối sau 24 giờ để chắc chắn không còn dịch vụ nào đang chạy ngầm.
