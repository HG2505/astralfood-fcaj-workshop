---
title: "Frontend Deploy & Kiểm thử"
date: 2026-12-07
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

#### 1. Build & Deploy React SPA lên Amazon S3 + CloudFront

1. Trong `frontend/.env.production`, trỏ API về CloudFront HTTPS của Backend:

```env
VITE_USE_MOCK=false
VITE_API_BASE_URL=https://d2mihrc22u6swg.cloudfront.net/api/v1
```

2. Build tĩnh, đồng bộ lên S3 Bucket Frontend và Invalidate Cache CloudFront:

```bash
cd frontend
npm install && npm run build
aws s3 sync dist/ s3://astralfood-frontend-<ACCOUNT_ID> --delete
aws cloudfront create-invalidation --distribution-id <FRONTEND_DIST_ID> --paths "/*"
```

3. **Xử lý SPA Routing (`403 / 404 → /index.html 200`):** Trong CloudFront Frontend Distribution → tab **Error pages**, tạo 2 Custom Error Responses ánh xạ HTTP `403` và `404` về đường dẫn **`/index.html`** kèm HTTP Response Code **`200`** để tải lại trang `/merchant` hay `/admin` không bị lỗi Access Denied.

#### 2. Kiểm thử API & Nghiệp vụ trên Production (Testing & Validation)

##### Test 1: Kiểm tra danh sách quán & điểm đánh giá thực tế
```bash
curl -s https://d2mihrc22u6swg.cloudfront.net/api/v1/stores
```
*Kỳ vọng:* HTTP `200`, trả danh sách các quán đang `is_active: true` kèm `category_tag`, `rating` trung bình thực tế và `review_count` (quán chưa có review trả `rating: 0`).

##### Test 2: Kiểm tra danh sách đánh giá khách hàng của 1 quán
```bash
curl -s https://d2mihrc22u6swg.cloudfront.net/api/v1/stores/<STORE_ID>/reviews
```
*Kỳ vọng:* HTTP `200`, trả `average_rating`, `review_count`, phân bố `distribution` (`1..5` sao) và mảng `reviews[]`.

##### Test 3: Kiểm tra Gemini AI Copilot sống trên EC2
```bash
curl -s -X POST https://d2mihrc22u6swg.cloudfront.net/api/v1/ai/generate-description \
  -H "Content-Type: application/json" \
  -d '{"productName":"Bún Bò Huế Đặc Biệt","keywords":"cay nồng, bò tái, chả cua"}'
```
*Kỳ vọng:* HTTP `200` với `"aiProvider": "gemini"`, `"aiModel": "gemini-flash-lite-latest"`, mô tả tiếng Việt, 4 tags và `suggestedPriceRange`.

##### Test 4: Kiểm thử kịch bản lỗi phân quyền RBAC
```bash
curl -i https://d2mihrc22u6swg.cloudfront.net/api/v1/admin/stores
```
*Kỳ vọng:* HTTP **`401 Unauthorized`** khi không gửi JWT Admin (hoặc **`403 Forbidden`** nếu dùng token của `CUSTOMER` / `MERCHANT`).

#### 3. Giám sát Logs & Chi phí (CloudWatch & Cost Explorer)

1. Mở **Amazon CloudWatch → Log groups → `/aws/lambda/astralfood-order-processor`**: xác nhận các bản ghi `ORDER_CREATED` và `ORDER_STATUS_UPDATED` hoàn tất xuất PDF lên S3 (`invoices/...pdf`), không còn lỗi retry lặp SQS.
2. Trên EC2 kiểm tra log trực tiếp bằng `pm2 logs astralfood-backend --lines 30`.
3. Mở **AWS Cost Explorer** kiểm tra biểu đồ chi phí từng dịch vụ giữ đúng ngân sách Free Tier / Credit dự kiến.

#### 4. Minh chứng Demo Sản phẩm Thực tế (Live Demo & Video)

- **Live Frontend Production (CloudFront + S3):** [https://dl2uzojz50nh6.cloudfront.net](https://dl2uzojz50nh6.cloudfront.net)
- **Live Backend API Production (CloudFront + WAF + EC2):** [https://d2mihrc22u6swg.cloudfront.net/api/v1](https://d2mihrc22u6swg.cloudfront.net/api/v1)
- **Video Demo End-to-End (Khách hàng → Chủ quán → Admin → PDF S3 & SES):** [AstralFood_Live_Demo_VuHuyDuc.mp4](https://huyduck2005.github.io/fcaj-internship-report/videos/AstralFood_Live_Demo_VuHuyDuc.mp4)
- **GitHub Repository Mã nguồn:** [https://github.com/KiroYHR/astral-food](https://github.com/KiroYHR/astral-food)

![Kết quả build TypeScript, chạy PM2 online và kiểm thử API RBAC qua CloudFront HTTPS](/images/5-Workshop/ec2-pm2-api-rbac-test.png)
*Hình 5.5a: Kết quả chạy `npm run build` (`tsc`), tiến trình PM2 `astralfood-backend` trạng thái `online` trên EC2 và kiểm thử endpoint bảo vệ RBAC qua CloudFront HTTPS.*

![Danh sách 85 Log streams thực tế của Lambda astralfood-order-processor trên Amazon CloudWatch](/images/5-Workshop/cloudwatch-lambda-logs.jpg)
*Hình 5.5b: Amazon CloudWatch Logs ghi nhận các Log streams thực thi hàm Lambda `astralfood-order-processor` trong quá trình chạy thật và kiểm thử.*

![Giao diện cổng Khách hàng AstralFood trên Production CloudFront](/images/5-Workshop/ui-customer-live.png)
*Hình 5.5c: Giao diện cổng Khách hàng (`Customer Portal`) vận hành trên Production (`dl2uzojz50nh6.cloudfront.net`) với danh mục quán, bộ lọc và cửa hàng TP.HCM từ RDS.*

![Giao diện Bảng điều phối đơn hàng Kanban của Chủ quán và Hóa đơn PDF S3](/images/5-Workshop/ui-merchant-kanban-live.png)
*Hình 5.5d: Bảng điều phối đơn hàng trực tuyến (`Merchant Hub`) theo từng trạng thái kèm nút tải hóa đơn VAT PDF trực tiếp từ Amazon S3.*

![Giao diện Bảng điều khiển Quản trị viên System Admin AstralFood](/images/5-Workshop/ui-admin-dashboard-live.png)
*Hình 5.5e: Bảng điều khiển Quản trị viên (`System Admin`) theo dõi GMV toàn sàn, tỷ lệ hoàn tất đơn, đối tác nhà hàng và phê duyệt cửa hàng.*
