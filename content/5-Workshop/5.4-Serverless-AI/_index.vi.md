---
title: "Serverless SQS, Lambda, SES & AI"
date: 2026-12-07
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

#### 1. Tạo Amazon SQS Queue tách tải bất đồng bộ

Tạo **Standard Queue** tên `astralfood-orders-queue` tại `ap-southeast-1`:

```bash
aws sqs create-queue --queue-name astralfood-orders-queue --region ap-southeast-1
```

Khi khách đặt đơn (`POST /api/v1/orders`) hoặc chủ quán đổi trạng thái đơn (`PATCH /api/v1/orders/:id/status`), Backend gọi `sendOrderEventToSQS()` bất đồng bộ để không chặn HTTP response.

#### 2. Triển khai AWS Lambda `astralfood-order-processor` (`Node.js 22.x`)

1. Tạo Execution Role cho Lambda gắn quyền đọc/xóa message SQS, ghi log CloudWatch, ghi hóa đơn lên S3 `astralfood-invoices-*` và gửi email qua `Amazon SES`.
2. Tạo Lambda function `astralfood-order-processor` dùng runtime **Node.js 22.x** (`256 MB`, Timeout `30s`) và kết nối **Event Source Mapping** từ `astralfood-orders-queue` với **`Batch size = 10`** và bật **`ReportBatchItemFailures`** *(Ghi chú Production Roadmap: nâng `VisibilityTimeout = 180s` và gắn thêm SQS Dead-Letter Queue `maxReceiveCount = 3`)*.
3. **Điểm kỹ thuật then chốt (Fault Isolation):** Trong môi trường **AWS SES Sandbox**, gửi email tới địa chỉ chưa xác thực sẽ bị ném lỗi `MessageRejected`. Để lỗi gửi mail không làm hỏng việc xuất hóa đơn PDF và không đẩy SQS vào vòng lặp retry vô hạn, Lambda xử lý hai tác vụ song song bằng **`Promise.allSettled`** và phân loại `isNonRetryableSesError()` để không đưa lỗi Sandbox vào `batchItemFailures`:

```javascript
const [invoiceResult, notificationResult] = await Promise.allSettled([
  processInvoice(orderData),
  processNotification(orderData),
]);

const errors = [];
if (invoiceResult.status === 'rejected') {
  errors.push({ task: 'invoice', reason: invoiceResult.reason });
}
if (
  notificationResult.status === 'rejected' &&
  !isNonRetryableSesError(notificationResult.reason)
) {
  errors.push({ task: 'notification', reason: notificationResult.reason });
}
// Chỉ trả về batchItemFailures khi có lỗi thật sự cần SQS retry
```

Đóng gói và deploy từ thư mục `lambda-workers`:

```powershell
cd lambda-workers
.\deploy-aws.ps1 -Region "ap-southeast-1" -SenderEmail "<YOUR_VERIFIED_SES_EMAIL>"
```

#### 3. Cấu hình Amazon SES Verify Email & Email Chào Mừng tự động

1. Trong **Amazon SES → Verified identities**, xác thực email người gửi (`SENDER_EMAIL`).
2. Khi có người dùng mới đăng ký (`POST /api/v1/auth/register`), Backend tự động gọi `VerifyEmailIdentityCommand` gửi thư mời xác nhận từ AWS.
3. Khi Frontend kiểm tra trạng thái kèm `?notifyWelcome=true` và SES trả `Success`, Backend tự gửi **1 Email Chào Mừng** mang thương hiệu AstralFood (chống gửi lặp nhờ `welcomeEmailSentCache`).

#### 4. Tích hợp Google Gemini AI Copilot (`v1beta` Cascade + Fallback)

Trong `backend/src/services/aiService.ts`, thay vì phụ thuộc cứng vào 1 model dễ bị deprecate (`404`) hoặc quá tải (`503`), API gọi trực tiếp REST endpoint `v1beta` kèm header `X-goog-api-key` với cơ chế **Model Cascade** và timeout `10s`:
1. `process.env.GEMINI_MODEL` (nếu cấu hình)
2. `gemini-flash-lite-latest` *(ưu tiên vì tốc độ phản hồi nhanh ~1.2 giây)*
3. `gemini-flash-latest`
4. Cuối cùng rơi về `buildSmartFallback()` tiếng Việt theo nhóm món (phở/bún, cơm, trà/cà phê, gà rán/burger, ăn vặt) để tính năng không bao giờ chết khi demo.

![Kiến trúc luồng xử lý đơn hàng Serverless SQS, Lambda, S3 PDF và SES](/images/5-Workshop/lambda-sqs-ses-architecture.jpg)
*Hình 5.4a: Đường ống xử lý hậu kỳ đơn hàng bất đồng bộ trên AWS (`ap-southeast-1`): `EC2` → `Amazon SQS` → `AWS Lambda (astralfood-order-processor)` → song song lưu hóa đơn PDF lên `Amazon S3` và gửi email qua `Amazon SES`, giám sát qua `CloudWatch`.*

![AWS Lambda astralfood-order-processor gắn SQS Trigger và mã nguồn xử lý](/images/5-Workshop/lambda-sqs-trigger-console.jpg)
*Hình 5.4b: Màn hình AWS Lambda Console của `astralfood-order-processor` với Trigger `SQS` nối thẳng vào Function overview và mã nguồn xử lý `notificationService.js`.*
