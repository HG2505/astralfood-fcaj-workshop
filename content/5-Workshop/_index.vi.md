---
title: "Workshop"
date: 2026-12-07
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Xây dựng Nền tảng Đặt Đồ Ăn Đa Kênh AstralFood trên AWS Cloud & Serverless

#### Tổng quan Workshop

Trong bài Workshop thực hành đầu – cuối (End-to-End Lab) này, bạn sẽ tự tay thiết kế và triển khai một nền tảng thương mại điện tử ẩm thực đa cửa hàng (**AstralFood — Multi-Tenant Food Marketplace**) chạy thực tế trên **Amazon Web Services (Region `ap-southeast-1` — Singapore)** với chi phí tối ưu trong hạn mức Free Tier.

Hệ thống kết hợp giữa **Core RESTful API (Node.js + Express + TypeScript + Prisma ORM trên Amazon EC2 & Amazon RDS PostgreSQL)** và **đường ống xử lý đơn hàng bất đồng bộ phi máy chủ (Amazon SQS → AWS Lambda Node.js 22.x → Amazon S3 PDF & Amazon SES)**, đồng thời tích hợp **S3 Presigned URL** để upload ảnh trực tiếp, **Amazon CloudFront + AWS WAF** bọc HTTPS ở tầng biên và **Google Gemini AI Copilot** hỗ trợ tạo nội dung thực đơn.

- **Giao diện Production (CloudFront + S3):** `https://dl2uzojz50nh6.cloudfront.net`
- **Backend API Production (CloudFront + WAF + EC2):** `https://d2mihrc22u6swg.cloudfront.net/api/v1`
- **Video Demo End-to-End:** `https://huyduck2005.github.io/fcaj-internship-report/videos/AstralFood_Live_Demo_VuHuyDuc.mp4`
- **Mã nguồn dự án (GitHub):** `https://github.com/KiroYHR/astral-food`

#### Nội dung thực hành (6 phần)

1. [Tổng quan kiến trúc & Lựa chọn dịch vụ AWS](5.1-workshop-overview/)
2. [Chuẩn bị môi trường, IAM Least Privilege & Tạo S3 Buckets](5.2-prerequisite/)
3. [Triển khai Amazon VPC, RDS PostgreSQL, EC2 Backend & CloudFront WAF](5.3-database-backend/)
4. [Triển khai Serverless SQS, AWS Lambda, Amazon SES & AI Copilot](5.4-serverless-ai/)
5. [Triển khai Frontend S3/CloudFront, Kiểm thử API & Giám sát CloudWatch](5.5-frontend-testing/)
6. [Dọn dẹp tài nguyên AWS (Clean-up)](5.6-cleanup/)
