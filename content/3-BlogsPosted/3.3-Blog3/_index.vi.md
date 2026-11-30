---
title: "Blog 3"
date: 2026-11-30
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# AMAZON SQS + AWS LAMBDA + SES SANDBOX: 3 BẪY THỰC TẾ KHI LÀM LUỒNG HẬU KỲ ĐƠN HÀNG SERVERLESS VÀ CÁCH XỬ LÝ

> **Tác giả:** Vũ Huy Đức (Huy Đứck)  
> **Link bài đăng gốc trên AWS Study Group VN:** https://www.facebook.com/groups/awsstudygroupfcj/posts/2353307685434190/

Chào mọi người, gần đây mình triển khai luồng xử lý hậu kỳ đơn hàng bất đồng bộ trên AWS (vùng `ap-southeast-1`) gồm 2 tác vụ sau khi chốt đơn là xuất hóa đơn PDF lưu lên **Amazon S3** và gửi email xác nhận qua **Amazon SES**. Lúc viết code và chạy unit test local thì mọi thứ xanh 100%, nhưng khi đưa lên chạy thật trên AWS và soi CloudWatch Logs thì lộ ra **3 lỗi rất dễ dính**. Mình chia sẻ lại ngắn gọn để anh em làm đồ án Serverless đỡ mất thời gian gỡ lỗi giống mình.

![Luồng xử lý hậu kỳ đơn hàng Serverless trên AWS: SQS, Lambda, S3 và SES](/images/3-BlogsPosted/blog3-sqs-lambda-s3-ses.jpg)

## 1. Gắn 2 Lambda vào chung 1 SQS Queue → đơn thì mất PDF, đơn thì mất email

Ban đầu mình tách 2 hàm Lambda riêng biệt (1 hàm tạo PDF, 1 hàm gửi mail) rồi gắn cả hai cùng lắng nghe một hàng đợi **Amazon SQS**.

- **Nguyên nhân:** Amazon SQS chạy theo cơ chế **Competing Consumers** — mỗi thông điệp chỉ được giao cho đúng **1 consumer** tại một thời điểm, không tự phát tán bản sao như Amazon SNS.
- **Cách xử lý:** Mình gộp lại thành **1 Lambda hợp nhất duy nhất** (`Node.js 22.x`, `256 MB RAM`, `Timeout 30s`) chạy song song 2 nhánh bằng `Promise.allSettled`, đồng thời bật **`ReportBatchItemFailures`** trên SQS Trigger (`BatchSize = 10`) để khi có lỗi mạng tạm thời thì SQS chỉ thử lại đúng đơn gặp lỗi thay vì lặp lại cả lô.

## 2. Vòng lặp retry vô hạn khi Amazon SES Sandbox trả lỗi MessageRejected

Trong môi trường thực tập/dev, Amazon SES ở chế độ **Sandbox** chỉ gửi được tới các địa chỉ email đã xác minh trước. Khi có đơn test dùng email chưa verify (ví dụ `customer@gmail.com`), SES lập tức từ chối bằng lỗi `MessageRejected`.

- **Hậu quả:** Nếu đẩy mọi lỗi vào `batchItemFailures`, SQS sẽ cứ hết Visibility Timeout lại đẩy đơn cũ vào Lambda liên tục, tạo **vòng lặp retry vô hạn** làm tràn CloudWatch Logs và tốn lượt gọi vô ích.
- **Cách xử lý:** Phân loại rõ lỗi tạm thời (`throttling`, `timeout` → cho retry) và lỗi cố định của SES Sandbox (`MessageRejected` → ghi log cảnh báo `WARN [SES][SKIPPED]` để đối soát và trả về `batchItemFailures` rỗng để dừng vòng lặp ngay lập tức).

## 3. Xuất hóa đơn PDF có watermark nhẹ 6,5 KB trong Lambda & sửa lỗi 403 Forbidden trên S3 an toàn

Thay vì đóng gói Chromium/Puppeteer nặng hàng trăm MB gây chậm cold start, mình dùng thư viện **PDFKit** thuần Node.js để vẽ thẳng hóa đơn A4 có watermark. Thời gian xử lý cả PDF lẫn gửi mail đo thật trên CloudWatch chỉ khoảng **1,1 giây/đơn**, dung lượng file PDF chỉ **6,5 KB**.

- **Lỗi `403` khi mở link PDF:** Dù Lambda đẩy file lên S3 thành công nhưng khách bấm tải vẫn bị chặn do S3 mặc định bật **Block Public Access**.
- **Cách xử lý an toàn:** Tuyệt đối không mở public cả bucket hay mở ACL. Mình giữ khóa 100% hai mục **Block ACLs**, chỉ gắn **Bucket Policy** cấp duy nhất quyền `s3:GetObject` trên đúng đường dẫn con `invoices/*` để link hóa đơn trả về `HTTP 200 OK` trong khi các thư mục khác vẫn bị chặn `403`.

## 4. Lưu ý phạm vi đồ án Free Tier và khi lên Production

- **Phân quyền IAM:** Tạo Execution Role riêng cho Lambda theo nguyên tắc **Least Privilege** (chỉ cấp quyền đọc/xóa trên đúng queue ARN, `s3:PutObject` trên tiền tố `invoices/*` và `ses:SendEmail`).
- **Chi phí tham khảo:** Ở quy mô **5.000 đơn/tháng**, Lambda, SQS và CloudWatch đều nằm gọn trong **AWS Free Tier** (tổng chi phí ước tính chỉ khoảng **0,05 – 0,55 USD/tháng**).
- **Khi mở rộng lên Production thật nên bổ sung thêm:**
  - Đặt SQS **`VisibilityTimeout` tối thiểu gấp 6 lần Lambda Timeout** (`180s` cho Lambda `30s`).
  - Gắn **Dead-Letter Queue (DLQ)** (`maxReceiveCount = 3`) để cô lập message lỗi bất thường.
  - Xin thoát **SES Sandbox** kèm xác thực domain **DKIM/SPF**.
  - Dùng **S3 Presigned GET URL** nếu hóa đơn chứa thông tin nhạy cảm.
  - Bật **S3 Lifecycle Policy** (`90 ngày Standard-IA`, `365 ngày Glacier IR`) và **CloudWatch Alarm**.

## Tài liệu tham khảo

- [Reporting batch item failures for Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html)
- [Configuring an Amazon SQS queue to trigger AWS Lambda (Visibility Timeout & DLQ)](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-configure-lambda-function-trigger.html)
- [Blocking public access & S3 Bucket Policies](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)
- [Moving out of the Amazon SES sandbox](https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html)

`#AWS` `#AWSStudyGroup` `#FCAJ` `#FirstCloudJourney` `#Serverless` `#AmazonSQS` `#AWSLambda` `#AmazonS3` `#AmazonSES`
