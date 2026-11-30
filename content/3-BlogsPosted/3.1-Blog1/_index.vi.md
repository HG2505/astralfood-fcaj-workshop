---
title: "Blog 1"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# FRONTEND HTTPS (CLOUDFRONT), BACKEND EC2 HTTP: BỌC HTTPS CHO API BẰNG CLOUDFRONT

> **Tác giả:** Trần Lê Gia Huy (Huy Trần)  
> **Link bài đăng gốc trên AWS Study Group VN:** https://www.facebook.com/groups/awsstudygroupfcj/posts/2352492748849017/

Đưa Frontend React lên Amazon CloudFront (HTTPS) rồi gọi sang Backend Node.js trên Amazon EC2 (HTTP cổng `8000`) là trình duyệt sẽ chặn ngay lỗi **Mixed Content**. Khi triển khai dự án **AstralFood** ở **FCAJ** (`ap-southeast-1`), thay vì dựng Application Load Balancer (ALB) tốn ~$18.4/tháng cố định (chưa tính phí LCU và chi phí domain vì AWS Certificate Manager không cấp chứng chỉ public cho địa chỉ IP hay `*.compute.amazonaws.com`), nhóm mình đặt thêm một **CloudFront Distribution** trước EC2 để bọc HTTPS miễn phí (bạn cũng có thể gộp chung vào CloudFront của Frontend qua Behavior `/api/*` để chạy Same-Origin và không cần lo CORS).

Tuy nhiên, CloudFront vốn được thiết kế để cache file tĩnh — dùng làm proxy cho REST API theo cấu hình mặc định rất dễ phát sinh lỗi. Dưới đây là cấu hình chuẩn và 4 bẫy kỹ thuật thực tế nhóm mình đã gặp.

![Kiến trúc bọc HTTPS cho Backend EC2 bằng Amazon CloudFront Custom Origin](/images/3-BlogsPosted/blog1-cloudfront-ec2-https.png)

## Cấu hình cốt lõi (Custom Origin → EC2 Public DNS)

- **Origin Protocol Policy:** `HTTP only` (điền đúng cổng ứng dụng, ví dụ: `8000`).
- **Viewer Protocol Policy:** `Redirect HTTP to HTTPS`.
- **Allowed HTTP Methods:** bật đầy đủ `GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE`.
- **Cache Policy:** `Managed-CachingDisabled`.
- **Origin Request Policy:** `Managed-AllViewer` (hoặc `Managed-AllViewerExceptHostHeader` nếu phía sau có reverse proxy như Nginx).

{{% notice info %}}
**Lưu ý về EC2 Origin & Elastic IP:** CloudFront Custom Origin chỉ chấp nhận domain name (như EC2 Public DNS), không nhận trực tiếp địa chỉ IP. Bạn nên gắn **Elastic IP** cho EC2 để tránh bị đổi Public DNS sau mỗi lần Stop/Start máy chủ — đồng thời lưu ý Elastic IP gắn trên EC2 đang ở trạng thái Stop vẫn bị tính phí Public IPv4 ở mức **$0.005/giờ**.
{{% /notice %}}

## 4 bẫy kỹ thuật rất dễ dính

### 1. Mất header Authorization (API trả 401)

Việc tắt cache (`Managed-CachingDisabled`) không tự động forward JWT trong header `Authorization`. CloudFront cũng không cho phép thêm lẻ header `Authorization` vào Custom Origin Request Policy, nên cách gọn và ổn định nhất là ghép cặp **`Managed-CachingDisabled`** + **`Managed-AllViewer`**.

### 2. Quên đổi Cache Policy mặc định (CachingOptimized)

Nếu giữ nguyên `Managed-CachingOptimized`, CloudFront sẽ cache luôn JSON trả về từ các API `GET` → người dùng đặt đơn xong gọi lại vẫn thấy dữ liệu cũ, thậm chí có nguy cơ lộ dữ liệu chéo giữa các user với nhau.

### 3. Lỗi CORS và 502 / 504

- **Lỗi CORS dù Backend đã cấu hình `cors()`:** thường do quên bật method `OPTIONS` ở Behavior hoặc không forward header `Origin` sang Origin.
- **`502 Bad Gateway`:** thường do nhập sai HTTP port ở cấu hình Origin hoặc ứng dụng Express trên EC2 đang tắt/crash.
- **`504 Gateway Timeout`:** Security Group chưa mở port cho CloudFront, hoặc các endpoint xử lý nặng (ví dụ: gọi AI) chạy vượt quá **30 giây timeout mặc định** của CloudFront.

### 4. Mở Security Group 0.0.0.0/0 cho cổng 8000

Mở `0.0.0.0/0` sẽ làm lộ thẳng IP EC2, bất kỳ ai cũng có thể gọi trực tiếp để bypass CloudFront/WAF.

- **Cách siết lớp mạng:** đổi Inbound Source trên Security Group sang Managed Prefix List **`com.amazonaws.global.cloudfront.origin-facing`** (lưu ý: prefix list này chiếm tới **55/60 rules** mặc định của một Security Group).
- **Cách chặn CloudFront distribution từ tài khoản AWS khác:** cấu hình CloudFront chèn thêm Custom Origin Header bí mật (ví dụ: `X-Origin-Verify`) và kiểm tra ở middleware Backend — nếu sai hoặc thiếu header thì trả về **`403 Forbidden`** ngay.

## Test nhanh sau khi deploy

- **Kiểm tra HTTPS và chắc chắn không bị cache:**

```bash
curl -i https://<cf-domain>/api/v1/health
```

Kết quả mong đợi: trả về `HTTP/2 200` và header `x-cache: Miss from cloudfront`.

- **Kiểm tra CORS và JWT:** gửi request `OPTIONS` kèm header `Origin` + `Access-Control-Request-Headers: Authorization`, sau đó kiểm tra tiếp request `GET` kèm `Authorization: Bearer <token>`.
- **Kiểm tra chặn gọi thẳng vào EC2:**

```bash
curl -i http://<ec2-ip>:8000/api/v1/health
```

Kết quả mong đợi: bị **timeout** (do Security Group chặn) hoặc trả về **`403`** (do middleware kiểm tra `X-Origin-Verify` chặn).

## Giới hạn và khi nào lên Production

Mô hình này rất phù hợp cho đồ án sinh viên nhờ tận dụng được gói **Always Free 1 TB truyền tải và 10 triệu request/tháng** của CloudFront. Tuy nhiên, kiến trúc có 2 giới hạn rõ ràng:

1. Chặng kết nối từ **CloudFront → EC2** vẫn chạy **HTTP** (chưa đạt end-to-end TLS).
2. Chỉ có **1 EC2 instance đặt trong Public Subnet** nên vẫn tồn tại **Single Point of Failure (SPOF)**.

Khi đưa hệ thống lên môi trường **Production**, cần nâng cấp kiến trúc sang **Private Subnet + Application Load Balancer (ALB) gắn chứng chỉ ACM (Custom Domain) + Auto Scaling + AWS WAF**.

## Tài liệu tham khảo

- [CloudFront Custom Origins (EC2)](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistS3AndCustomOrigins.html)
- [Managed Origin Request Policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-origin-request-policies.html)
- [Managed Cache Policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-cache-policies.html)
- [CloudFront Managed Prefix List](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/LocationsOfEdgeServers.html)

`#AWS` `#FCAJ` `#AWSStudyGroup` `#AmazonCloudFront` `#AmazonEC2` `#CloudSecurity`
