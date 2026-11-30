---
title: "Blog 2"
date: 2026-11-30
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# TỪ LOCAL MOCK LÊN PRODUCTION AWS (S3 + CLOUDFRONT + WAF + SES + SQS/LAMBDA): 5 BÀI HỌC THỰC TẾ KHI LÀM NỀN TẢNG MULTI-TENANT

> **Tác giả:** Hà Quang Huy (Kiro Huy)  
> **Link bài đăng gốc trên AWS Study Group VN:** https://www.facebook.com/groups/awsstudygroupfcj/posts/2352518148846477/

Chào mọi người, mình đang thực tập trong chương trình **First Cloud AI Journey (FCAJ)**. Trong kỳ thực tập, nhóm mình xây dựng **AstralFood** — một nền tảng đặt đồ ăn trực tuyến đa cửa hàng (**Multi-Tenant**) gồm 3 phân hệ tách biệt (**Khách hàng**, **Chủ quán**, **Quản trị viên**) trên hạ tầng AWS (**Amazon S3, Amazon CloudFront, AWS WAF, Amazon EC2, Amazon RDS PostgreSQL, Amazon SQS, AWS Lambda và Amazon SES**).

Mình phụ trách toàn bộ phần Frontend (**React 19 + TypeScript + Vite**) và triển khai CDN. Lúc chạy ở chế độ Mock trên máy cá nhân thì mọi thứ khá mượt, nhưng khi chuyển sang Production API thật trên AWS, không ít lỗi "nhỏ mà đau" mới bắt đầu lộ ra. Mình tổng hợp lại **5 bài học thực tế** đã trực tiếp gặp và xử lý, hy vọng hữu ích cho các bạn đang chuẩn bị đưa đồ án từ local lên AWS.

![Kiến trúc Multi-Tenant của AstralFood trên AWS](/images/3-BlogsPosted/blog2-astralfood-architecture.jpg)

## 1. S3 + CloudFront cho React SPA: F5 ở trang con là ăn 403/404 và bẫy dính cache cũ

Khi deploy React SPA lên S3 Static Hosting và đặt sau Amazon CloudFront, vào trang chủ `/` thì bình thường, nhưng bấm **F5** ở các đường dẫn con như `/merchant` hay `/orders` là nhận ngay lỗi `403`/`404`.

- **Nguyên nhân:** CloudFront chuyển nguyên path xuống S3, còn S3 tìm đúng object key có tên đó trong bucket và báo không tồn tại (`403`/`404`).
- **Cách xử lý:** Cấu hình **Custom Error Responses** trên CloudFront ánh xạ mã lỗi `403` và `404` về `/index.html` với HTTP Response Code `200 OK` để React Router tiếp quản việc điều hướng ở phía trình duyệt.
- **Lưu ý quan trọng:** Nên tách riêng CloudFront Distribution cho Frontend và Backend API. Nếu gộp chung không khéo, lỗi `403`/`404` thật từ API có nguy cơ bị rewrite ngược thành trang HTML `/index.html`.
- **Bẫy dính bản cũ sau deploy:** Mỗi lần upload `dist/` mới lên S3, cần tạo CloudFront Invalidation `"/*"`. Lưu ý AWS miễn phí **1.000 path invalidation/tháng** cho toàn account (`"/*"` được tính là 1 path, thay vì gửi hàng chục file lẻ dễ chạm hạn mức).

## 2. Bỏ Base64, chuyển sang Upload ảnh thẳng lên S3 bằng Presigned URL

Ban đầu lúc làm giao diện tạo món ăn và logo cửa hàng, tụi mình dùng `FileReader.readAsDataURL` chuyển ảnh thành chuỗi Base64 gửi thẳng vào API. Cách này test nhanh nhưng khi chạy thật sẽ làm phình kích thước payload (**~33%**) và gây nặng cho EC2 lẫn PostgreSQL RDS (`db.t4g.micro`).

- **Luồng chuẩn khi lên AWS:** Frontend gọi API xin **Presigned URL** (Backend kiểm tra quyền JWT và tạo key) → Trình duyệt dùng URL đó gọi HTTP `PUT` (`axios.put`) đẩy file ảnh thẳng lên S3 → Frontend gửi URL sạch về Backend để lưu vào RDS.
- **Hai điểm rất dễ dính lỗi `403` khi làm thật:**
  - Quên cấu hình **CORS trên S3 bucket** cho phép method `PUT` từ domain CloudFront của Frontend.
  - Header `Content-Type` lúc trình duyệt gửi `PUT` không khớp với `Content-Type` đã ký khi tạo Presigned URL phía Backend, dẫn đến lỗi **`403 SignatureDoesNotMatch`**.

## 3. Xử lý trải nghiệm người dùng khi đang chạy AWS SES Sandbox

Để xác thực email đăng ký và gửi thông báo đơn hàng trên dự án thực tập, nhóm dùng Amazon SES ở chế độ **Sandbox** (chỉ gửi được email tới những địa chỉ đã được xác minh trước). Nếu giao diện chỉ báo *"Kiểm tra email"* rồi đứng im, người dùng rất dễ bỏ dở hoặc không biết mình đã xác nhận xong hay chưa.

- **Cách tụi mình xử lý UX:** Sau khi đăng ký, hiển thị màn hình hướng dẫn xác thực kèm banner nhắc trạng thái (`SesVerificationBanner`), đồng thời lắng nghe sự kiện `focus` / `visibilitychange` trên trình duyệt kết hợp **polling định kỳ 4 giây** để tự động kiểm tra trạng thái xác minh ngay khi người dùng bấm link trong email và quay lại tab ứng dụng.
- **Khi đưa sản phẩm ra người dùng thật bên ngoài:** Cần gửi yêu cầu thoát chế độ Sandbox lên **Production Access** trên AWS SES và xác thực tên miền (**DKIM/SPF**) để gửi mail tới mọi địa chỉ mà không phải verify thủ công từng người.

## 4. Tách tác vụ nặng qua SQS + Lambda, bọc API bằng CloudFront + WAF & thiết kế Fallback

Với một đơn hàng hoàn tất, hệ thống cần tạo hóa đơn PDF lưu lên S3 và gửi email thông báo. Nếu xử lý đồng bộ toàn bộ ngay trong request đặt đơn trên EC2 (`t3.micro`), người dùng sẽ phải chờ rất lâu và dễ timeout khi nhiều đơn vào cùng lúc.

- **Giải pháp:** EC2 sau khi ghi nhận đơn vào PostgreSQL sẽ đẩy message vào **Amazon SQS** (`astralfood-orders-queue`) và trả kết quả đặt đơn ngay cho người dùng. Phía sau, **AWS Lambda** (`Node.js 22.x`) nhận message từ hàng đợi để xử lý bất đồng bộ việc xuất hóa đơn PDF lên S3 và gửi mail.
- **Lớp bảo vệ API:** Toàn bộ lưu lượng gọi Backend đều đi qua **CloudFront + AWS WAF** HTTPS trước khi tới EC2, tránh lộ IP trực tiếp và chặn các request bất thường ở tầng biên.
- **Kinh nghiệm phối hợp Frontend–Backend khi deploy độc lập:** Khi phát triển tính năng mới (ví dụ banner Top 4 món bán chạy hôm qua qua endpoint mới `/products/top-selling`), nếu Frontend deploy lên CloudFront trước Backend vài tiếng sẽ gặp lỗi `404` làm trắng card giao diện. Tụi mình luôn viết thêm một nhánh **fallback nhẹ** ở Frontend (lấy tạm 4 món nổi bật từ danh sách quán đang hoạt động nếu endpoint mới trả `404`), giúp giao diện vẫn hoạt động bình thường trước và sau khi Backend cập nhật lên EC2.

![Các luồng AWS cốt lõi của AstralFood: S3 Presigned URL, SES Sandbox UX và xử lý đơn hàng bất đồng bộ SQS + Lambda](/images/3-BlogsPosted/blog2-aws-flows-presigned-ses-sqs.jpg)

## 5. Đồng bộ trạng thái 3 vai trò (Multi-Tenant) & bẫy F5 nháy trang Login

Vì hệ thống có 3 vai trò tương tác chéo (**Admin** duyệt quán → **Chủ quán** được mở khóa tab quản lý; **Khách** đặt đơn → **Chủ quán** nhận đơn → **Khách** theo dõi trạng thái chế biến/giao hàng), nên nếu bắt người dùng bấm F5 mới thấy thay đổi thì trải nghiệm rất gãy.

- **Ở giai đoạn MVP:** Thay vì dựng hạ tầng WebSocket ngay từ đầu, tụi mình áp dụng polling có điều kiện và phân tầng chu kỳ hợp lý: **4 giây** cho khách hàng đang ở màn theo dõi đơn, **5 giây** cho chủ quán ở bảng điều phối/chờ thẩm định, và **8 giây** cho Admin khi ở tab duyệt quán (tự động dừng khi chuyển tab hoặc rời trang). Khi lượng truy cập lớn hơn, hướng nâng cấp chuẩn sẽ là **WebSocket** hoặc **Server-Sent Events (SSE)** để giảm request thừa.
- **Bẫy F5 nháy về trang Login trên SPA:** Nếu Auth Store (**Zustand**) đọc dữ liệu đăng nhập từ `localStorage` một cách bất đồng bộ sau lần render đầu tiên, `ProtectedRoute` sẽ thấy `user === null` trong tích tắc và đẩy người dùng về trang Login dù vẫn còn JWT hợp lệ. Cách sửa dứt điểm là **hydrate phiên đăng nhập đồng bộ ngay lúc khởi tạo store** trước khi router kiểm tra quyền.

## Checklist nhanh trước khi đưa React SPA + AWS lên Production

![Checklist đưa React SPA và hạ tầng AWS lên Production](/images/3-BlogsPosted/blog2-production-checklist.jpg)

- Đã cấu hình **Custom Error Responses** (`403`/`404` → `/index.html` `200 OK`) trên CloudFront cho Frontend chưa?
- S3 bucket chứa ảnh upload qua Presigned URL đã bật đúng **CORS cho method `PUT`** và khớp **`Content-Type`** chưa?
- Đã tách **CloudFront Invalidation `"/*"`** thành bước cố định sau mỗi lần đẩy `dist/` mới lên S3 chưa?
- Đã kiểm tra tài khoản **không bị nháy redirect Login khi F5** ở các route bảo vệ bởi RBAC chưa?
- Các tác vụ chậm (xuất PDF, gửi mail) đã được đẩy sang **SQS + Lambda** để tránh nghẽn API chính chưa?
- Đã đặt ngưỡng cảnh báo chi phí trên **AWS Budgets** trước khi chạy test liên tục chưa?

## Tài liệu tham khảo

- [CloudFront Custom Error Responses](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/custom-error-pages.html)
- [Uploading objects with presigned URLs (S3)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html)
- [Moving out of the Amazon SES sandbox](https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html)
- [Using AWS Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)

`#AWS` `#AWSStudyGroup` `#AWSVietnam` `#FCAJ` `#FirstCloudJourney` `#AmazonS3` `#CloudFront` `#AmazonSES` `#Serverless` `#CloudArchitecture`
