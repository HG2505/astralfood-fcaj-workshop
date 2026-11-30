---
title: "Event 3"
date: 2026-10-02
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch “Fireside Chat with Dr. Werner Vogels”

- **Tên sự kiện:** Fireside Chat with Dr. Werner Vogels
- **Thời gian:** Thứ Sáu ngày 02/10/2026
- **Địa điểm:** Văn phòng AWS Việt Nam — Tầng 26, Tòa nhà Bitexco Financial Tower, số 02 Hải Triều, TP. Hồ Chí Minh
- **Diễn giả & Điều phối:**
  - **Dr. Werner Vogels** – CTO, Amazon.com
  - **Nguyễn Gia Hưng** – Solutions Architect Manager, AWS Vietnam
  - **Mỹ Nguyễn (My Nguyen)** – Sr. Prototyping Architect, AWS Vietnam
- **Vai trò:** Người tham dự (Attendee)

### Mục đích của sự kiện

Buổi trò chuyện thân mật (**Fireside Chat**) dành cho cộng đồng builder và sinh viên thực tập **First Cloud AI Journey (FCAJ)** tại văn phòng AWS Việt Nam (Bitexco), tạo cơ hội lắng nghe trực tiếp những chia sẻ sâu sắc về kiến trúc hệ thống, trí tuệ nhân tạo (AI) và tư duy làm kỹ thuật từ **Dr. Werner Vogels** cùng đội ngũ lãnh đạo kỹ thuật **AWS Việt Nam** (anh **Nguyễn Gia Hưng** và chị **Mỹ Nguyễn**).

### Nội dung trao đổi nổi bật

- **Tư duy thiết kế kiến trúc đám mây tin cậy và tinh gọn chi phí (*Frugal Architecture* & *Evolutionary Architecture*):** Cách tiếp cận kiến trúc không tách rời yếu tố chi phí, xem chi phí như một chỉ số đo lường chất lượng kỹ thuật và luôn giữ hệ thống đủ linh hoạt để tiến hóa theo quy mô thực tế.
- **Ứng dụng AI / Generative AI tạo giá trị thực cho khách hàng:** Trao đổi về cách công nghệ AI hỗ trợ kỹ sư phần mềm tăng tốc thử nghiệm, tự động hóa tác vụ lặp và giải quyết những bài toán cụ thể của người dùng cuối.
- **Tinh thần học hỏi liên tục, thử nghiệm nhanh (*Prototyping*) & *Customer Obsession* (*"Now Go Build"*):** Khuyến khích các kỹ sư trẻ chủ động xây dựng sản phẩm thực tế, đo lường từ phản hồi người dùng và không ngừng tinh chỉnh hệ thống.

### Những kiến thức & bài học rút ra

- Thiết kế hệ thống luôn cần gắn liền với **kiểm soát chi phí** và **độ ổn định vận hành**, đặc biệt trong giai đoạn sản phẩm mới hình thành.
- Mọi lựa chọn công nghệ đều nên xuất phát từ **vấn đề thực tế của người dùng**, tránh chạy theo kiến trúc phức tạp mang tính hình thức.
- Luôn **đo lường thực tế** (chi phí, độ trễ, logs) và **cải tiến kiến trúc theo từng giai đoạn phát triển** thay vì cố tối ưu quá mức ngay từ ngày đầu.

### Ứng dụng vào dự án thực tập (AstralFood)

Nhóm áp dụng trực tiếp tư duy thiết kế tinh gọn và tối ưu chi phí (*cost-aware architecture*) vào hạ tầng **AstralFood** trong phạm vi ngân sách Free Tier / sinh viên:

- Bọc HTTPS cho API bằng **Amazon CloudFront** trước EC2 thay vì dựng ALB cố định tốn chi phí hàng tháng.
- Tách tác vụ hậu kỳ (tạo hóa đơn PDF nhẹ ~6,5 KB bằng PDFKit và gửi email) sang **Amazon SQS + AWS Lambda** để giải phóng luồng đặt đơn chính trên EC2.
- Theo dõi chặt log và chỉ số thực tế qua **Amazon CloudWatch** và cảnh báo chi phí qua **AWS Budgets**.

### Trải nghiệm cá nhân trong sự kiện

Đây là một trong những kỷ niệm đáng nhớ nhất trong suốt kỳ thực tập FCAJ khi mình được tham gia buổi Fireside Chat ấm cúng cùng **CTO của Amazon** và các anh/chị **Solutions Architect / Prototyping Architect** của AWS Việt Nam ngay tại sảnh sự kiện tầng 26 Bitexco. Không khí gần gũi, thẳng thắn của buổi trò chuyện mang lại nhiều cảm hứng nghề nghiệp và củng cố tinh thần *"Now Go Build"* cho chặng đường phát triển dự án cùng nhóm.

### Một số hình ảnh khi tham gia sự kiện

![Check-in sự kiện Fireside Chat with Dr. Werner Vogels ngày 02/10/2026 tại văn phòng AWS Việt Nam](/images/4-EventParticipated/event3-fireside-chat-werner-1.jpg)

![Không khí buổi Fireside Chat cùng cộng đồng First Cloud AI Journey tại tầng 26 Bitexco Financial Tower](/images/4-EventParticipated/event3-fireside-chat-werner-2.jpg)
