---
title: "Workshop"
date: 2026-12-07
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Building AstralFood — AI-Powered Omnichannel Food Ordering Platform on AWS

#### Workshop Overview

In this end-to-end hands-on workshop, you will architect and deploy **AstralFood**, a production-ready **Multi-Tenant Food Marketplace** on **Amazon Web Services (`ap-southeast-1` — Singapore)** designed to stay within AWS Free Tier limits.

The architecture pairs a TypeScript **Core REST API (Node.js + Express + Prisma ORM on Amazon EC2 & Amazon RDS PostgreSQL)** with an asynchronous **Serverless fulfillment pipeline (Amazon SQS → AWS Lambda Node.js 22.x → Amazon S3 PDF & Amazon SES)**, **S3 Presigned PUT URLs** for direct image uploads, **Amazon CloudFront + AWS WAF** for HTTPS edge protection, and **Google Gemini AI Copilot** for automated Vietnamese menu authoring.

- **Live Production Frontend (CloudFront + S3):** `https://dl2uzojz50nh6.cloudfront.net`
- **Live Production Backend API (CloudFront + WAF + EC2):** `https://d2mihrc22u6swg.cloudfront.net/api/v1`
- **End-to-End Live Video Demo:** `https://huyduck2005.github.io/fcaj-internship-report/videos/AstralFood_Live_Demo_VuHuyDuc.mp4`
- **Project Source Code (GitHub):** `https://github.com/KiroYHR/astral-food`

#### Workshop Modules (6 Parts)

1. [Architecture Overview & AWS Service Selection](5.1-workshop-overview/)
2. [Prerequisites, IAM Least Privilege & S3 Buckets Setup](5.2-prerequisite/)
3. [Amazon VPC, RDS PostgreSQL, EC2 Backend & CloudFront WAF](5.3-database-backend/)
4. [Serverless Pipeline (SQS, Lambda, SES) & Gemini AI Integration](5.4-serverless-ai/)
5. [Frontend S3/CloudFront Deploy, Live API Testing & CloudWatch](5.5-frontend-testing/)
6. [Resource Clean-up](5.6-cleanup/)
