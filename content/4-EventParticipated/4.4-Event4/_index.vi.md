---
title: "Event 4"
date: 2026-10-24
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

# Bài thu hoạch “FCAJ Meetup: Hear, Think, Speak — Building a Vietnamese AI Voice Contact Center on AWS”

- **Tên sự kiện:** FCAJ Meetup — Hear, Think, Speak: Building a Vietnamese AI Voice Contact Center on AWS (Revve on AWS)
- **Thời gian:** Thứ Bảy ngày 24/10/2026
- **Địa điểm:** Văn phòng AWS Việt Nam — Tầng 26, Tòa nhà Bitexco Financial Tower, số 02 Hải Triều, TP. Hồ Chí Minh
- **Đơn vị chia sẻ:** Revve & Cộng đồng First Cloud AI Journey (FCAJ)
- **Vai trò:** Người tham dự (Attendee)

### Mục đích của sự kiện

Buổi sinh hoạt kỹ thuật định kỳ của cộng đồng FCAJ chia sẻ kinh nghiệm thực tế từ **Revve** khi xây dựng hệ thống tổng đài AI bằng giọng nói tiếng Việt trên hạ tầng AWS, đi sâu vào các mô hình kiến trúc Voice AI, độ trễ cuộc gọi và bài toán bảo mật khi triển khai cho doanh nghiệp ngân hàng.

### Nội dung kỹ thuật nổi bật

#### 1. 3 hướng xây dựng Voice Agent (Voice AI 101)

- **Cascade (ASR → LLM → TTS):** Chuyển giọng nói thành văn bản, xử lý qua LLM rồi tổng hợp lại thành giọng nói; ưu điểm lớn nhất là có lớp văn bản ở giữa làm điểm kiểm soát guardrails và có thể chọn riêng model STT/TTS tiếng Việt phù hợp nhất.
- **Speech-to-Speech (S2S, half duplex):** Một model nhận và phát thẳng âm thanh (ví dụ Amazon Nova 2 Sonic), giúp giảm bớt một bước trễ và giữ được ngữ điệu nhưng khả năng áp dụng guardrails còn hạn chế và chưa hỗ trợ đầy đủ tiếng Việt (`vi-VN`).
- **Full duplex S2S:** Nghe và nói song song trên 2 luồng mở liên tục (ví dụ OpenAI Realtime, Gemini Live), cho phép chêm lời tự nhiên (*"ừ, vâng"*) nhưng chi phí tự host GPU lớn và hiện chủ yếu hỗ trợ tiếng Anh.
- **Lựa chọn thực tế trên AWS cho tổng đài doanh nghiệp:** Hiện tại mô hình **Cascade** là phương án sẵn sàng đưa vào Production (trên AWS có thể kết hợp Amazon Transcribe streaming `vi-VN` + Amazon Bedrock + TTS hoặc tự host STT/TTS tiếng Việt trên GPU).

#### 2. Giải phẫu một cuộc gọi thực tế (Anatomy of one call)

- **Luồng xử lý:** Caller (PSTN / Web) ↔ SIP server (EC2, IP tĩnh) ↔ Media server (WebRTC room) ↔ **Voice Agent Worker trên Amazon EKS** (`Noise cancel: Krisp` → `VAD + turn detection: Silero, Smart Turn` → `STT self-hosted GPU` → `LLM + flow engine kết nối Amazon Bedrock qua PrivateLink kèm tools & RAG` → `TTS self-hosted GPU` → trả audio về Media server).
- **Các chỉ số độ trễ và tương tác đáng chú ý:** chờ kết thúc lượt nói `0.3 – 1.8 giây` (endpointing mặc định cho tiếng Việt), thời gian ra token đầu tiên của LLM khoảng `0.47 giây` khi có prompt cache (`+0.3 giây` mỗi 1k token chưa cache), và chỉ cần `0.3 giây` tiếng nói của khách để ngắt lời (*barge-in*) trong khi các từ đệm như *"vâng, dạ"* không làm gián đoạn bot.
- **Hậu kỳ sau cuộc gọi:** lưu file ghi âm lên **Amazon S3**, tạo transcript, tóm tắt nội dung, chấm điểm chất lượng (QC scorecard) cho mọi cuộc gọi và gửi webhook về hệ thống CRM của ngân hàng.

#### 3. Kiến trúc triển khai trong tài khoản AWS của khách hàng (Revve on AWS)

- Toàn bộ hệ thống chạy gói gọn trong 1 AWS Region (Multi-AZ VPC) ngay bên trong AWS Account của khách hàng, kết nối về mạng ngân hàng (Agent/Admin, CRM/Core Banking, SIP Trunk nhà mạng) qua **AWS Direct Connect / Site-to-Site VPN** và **Transit Gateway**.
- Hệ thống được phân lớp rõ ràng: tầng biên dùng **AWS WAF**, **Application Load Balancer (HTTPS 443)**, **Network Load Balancer (TURN cho WebRTC)** và cụm **EC2 SIP servers** (IP tĩnh ngoài EKS); tầng tính toán chạy **Amazon EKS** gồm node group CPU cho Voice Agent và node group GPU (**EC2 G4dn – NVIDIA T4** cho Retrieval, **EC2 G6 – NVIDIA L4** cho STT/TTS); gọi **Amazon Bedrock qua AWS PrivateLink**; tầng dữ liệu đặt trong Private Subnets với **Amazon RDS PostgreSQL 17 Multi-AZ**, **ElastiCache Redis** và **Amazon S3**, đi kèm **Secrets Manager**, **AWS KMS**, **CloudWatch**, **Prometheus + Grafana** và **GuardDuty**.

### Những kiến thức & bài học rút ra

- Hiểu rõ lý do kỹ thuật đằng sau việc chọn kiến trúc thực dụng (**Cascade** kết hợp tự host STT/TTS tiếng Việt) thay vì chạy theo mô hình mới nhất nhưng chưa đáp ứng guardrails và tiếng Việt trong môi trường doanh nghiệp, ngân hàng.
- Thấy rõ cách các dịch vụ AWS (VPC Multi-AZ, Private Subnets, PrivateLink, WAF, ALB/NLB, EKS, RDS, Redis, S3, KMS, CloudWatch) phối hợp với nhau trong một hệ thống Production đòi hỏi độ trễ thấp và bảo mật chặt chẽ.
- Rút thêm kinh nghiệm áp dụng cho hướng xử lý hậu kỳ và AI trong đồ án **AstralFood**: tách biệt bước tương tác thời gian thực với bước hậu kỳ (lưu S3, tổng hợp dữ liệu, gọi webhook/gửi thông báo), đồng thời kiểm soát độ trễ phản hồi LLM bằng prompt gọn và cache/fallback hợp lý.

### Trải nghiệm cá nhân & Minh chứng tham dự

Buổi meetup mang lại góc nhìn thực tế vì diễn giả đi thẳng vào sơ đồ kiến trúc Production, số liệu độ trễ đo được và lý do chọn từng thành phần trên AWS thay vì chỉ trình bày lý thuyết chung.

![Hình ảnh check-in minh chứng tham dự FCAJ Meetup: Hear, Think, Speak tại văn phòng AWS Việt Nam (24/10/2026)](/images/4-EventParticipated/event5-fcaj-meetup-checkin.jpg)
