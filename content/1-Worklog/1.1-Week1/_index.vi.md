---
title: "Worklog Tuần 1"
date: 2026-09-21
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu tuần 1 (21/09/2026 – 25/09/2026):

* Làm quen với team First Cloud AI Journey, mentor hướng dẫn và nắm rõ nội quy văn phòng (lịch đăng ký, check-in, trang phục).
* Nắm tổng quan kiến trúc đám mây AWS, các nhóm dịch vụ Compute, Storage, Networking và thực hành AWS CLI.

### Các công việc đã triển khai trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Định hướng kỳ thực tập Workforce Bootcamp - FCAJ; đọc nội quy làm việc, quy trình đăng ký lên văn phòng và phân nhóm dự án 3 thành viên. | 21/09/2026 | 21/09/2026 | [FCAJ Rules](https://hcm-rules.awsfcaj.com/) |
| 3 | Tìm hiểu tổng quan AWS Global Infrastructure (Regions, Availability Zones), tài khoản AWS và nguyên tắc bảo mật Least Privilege với AWS IAM. | 22/09/2026 | 22/09/2026 | [AWS IAM Docs](https://docs.aws.amazon.com/iam/) |
| 4 | Cài đặt AWS CLI v2, tạo IAM User, cấu hình profile với default region ap-southeast-1 (Singapore) và kiểm tra quyền truy cập qua `aws sts get-caller-identity`. | 23/09/2026 | 23/09/2026 | [AWS CLI Docs](https://docs.aws.amazon.com/cli/) |
| 5 | Học kiến thức cơ bản về Amazon EC2 (AMI, Instance Type t3.micro, EBS, Key Pair, Security Groups) và mô hình mạng Amazon VPC. | 24/09/2026 | 24/09/2026 | [Amazon VPC Docs](https://docs.aws.amazon.com/vpc/) |
| 6 | Thực hành tạo máy ảo EC2 Ubuntu trong Free Tier, kết nối SSH / EC2 Instance Connect và làm quen với theo dõi chi phí trên AWS Billing. | 25/09/2026 | 25/09/2026 | [Amazon EC2 Docs](https://docs.aws.amazon.com/ec2/) |

### Kết quả đạt được tuần 1:

* Nắm rõ quy trình làm việc tại văn phòng FCAJ và thiết lập xong môi trường AWS CLI để thao tác song song với Management Console.
* Khởi tạo được EC2 instance đầu tiên kèm Security Group cơ bản và hình thành thói quen kiểm tra chi phí trên AWS Billing.
