---
title: "Blog 1"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# FRONTEND HTTPS (CLOUDFRONT), BACKEND EC2 HTTP: WRAPPING HTTPS FOR YOUR API WITH CLOUDFRONT

> **Author:** Trần Lê Gia Huy (Huy Trần)  
> **Original Post on AWS Study Group VN:** https://www.facebook.com/groups/awsstudygroupfcj/posts/2352492748849017/

Deploying a React frontend on Amazon CloudFront (HTTPS) and calling a Node.js backend on Amazon EC2 (HTTP port `8000`) immediately triggers a **Mixed Content** block in the browser. While building the **AstralFood** project at **FCAJ** (`ap-southeast-1`), instead of provisioning an Application Load Balancer (ALB) costing ~$18.4/month fixed (excluding LCU charges and a custom domain, since AWS Certificate Manager does not issue public certificates for raw IP addresses or `*.compute.amazonaws.com`), our team placed a **CloudFront Distribution** in front of EC2 to wrap HTTPS at zero extra cost (you can also merge it into the Frontend CloudFront distribution via an `/api/*` Behavior to run Same-Origin and eliminate CORS altogether).

However, CloudFront is designed for static asset caching — using it as a reverse proxy for a REST API with default settings easily causes subtle issues. Below is the standard configuration and 4 real-world pitfalls our team ran into.

![Wrapping HTTPS for an EC2 Backend with Amazon CloudFront Custom Origin](/images/3-BlogsPosted/blog1-cloudfront-ec2-https.png)

## Core Configuration (Custom Origin → EC2 Public DNS)

- **Origin Protocol Policy:** `HTTP only` (specify your application port, e.g. `8000`).
- **Viewer Protocol Policy:** `Redirect HTTP to HTTPS`.
- **Allowed HTTP Methods:** enable all methods `GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE`.
- **Cache Policy:** `Managed-CachingDisabled`.
- **Origin Request Policy:** `Managed-AllViewer` (or `Managed-AllViewerExceptHostHeader` if EC2 sits behind Nginx).

{{% notice info %}}
**Note on EC2 Origin & Elastic IP:** A CloudFront Custom Origin only accepts a domain name (such as the EC2 Public DNS), not a raw IP address directly. You can attach an **Elastic IP** to your EC2 instance so its Public DNS remains consistent across Stop/Start cycles — keep in mind that an Elastic IP attached to a stopped EC2 instance still incurs Public IPv4 charges of **$0.005/hour**.
{{% /notice %}}

## 4 Common Technical Pitfalls

### 1. Missing Authorization Header (API Returns 401)

Disabling caching (`Managed-CachingDisabled`) does not automatically forward JWTs in the `Authorization` header. CloudFront also forbids adding `Authorization` manually into a Custom Origin Request Policy, so pairing **`Managed-CachingDisabled`** with **`Managed-AllViewer`** is the cleanest solution.

### 2. Forgetting to Change the Default Cache Policy (CachingOptimized)

Keeping `Managed-CachingOptimized` causes CloudFront to cache JSON responses from `GET` endpoints → users still see stale order state right after checkout, and you even risk cross-user data leakage.

### 3. CORS Errors and 502 / 504 Responses

- **CORS fails even when Backend configures `cors()`:** usually caused by forgetting to enable the `OPTIONS` HTTP method or not forwarding the `Origin` header.
- **`502 Bad Gateway`:** wrong custom Origin port configured in CloudFront, or the Express application on EC2 is stopped/crashed.
- **`504 Gateway Timeout`:** Security Group inbound rules do not allow the port, or heavy endpoints (such as AI calls) exceed CloudFront's **default 30-second origin response timeout**.

### 4. Opening Security Group 0.0.0.0/0 on Port 8000

Opening `0.0.0.0/0` exposes the raw EC2 IP so anyone can call port `8000` directly and bypass CloudFront/WAF.

- **Network-layer hardening:** change the Security Group inbound source to the AWS Managed Prefix List **`com.amazonaws.global.cloudfront.origin-facing`** (note: this prefix list consumes **55 out of 60 default rules** per Security Group).
- **Blocking distributions from other AWS accounts:** configure CloudFront to inject a secret Custom Origin Header (e.g., `X-Origin-Verify`) and verify it in Backend middleware — return **`403 Forbidden`** immediately if missing or mismatched.

## Quick Verification After Deployment

- **Verify HTTPS and confirm responses are never cached:**

```bash
curl -i https://<cf-domain>/api/v1/health
```

Expected output: `HTTP/2 200` and `x-cache: Miss from cloudfront`.

- **Verify CORS and JWT forwarding:** send an `OPTIONS` preflight request with `Origin` + `Access-Control-Request-Headers: Authorization`, then test a `GET` request carrying an `Authorization: Bearer <token>` header.
- **Verify direct bypass is blocked:**

```bash
curl -i http://<ec2-ip>:8000/api/v1/health
```

Expected output: connection **timeout** (blocked by Security Group) or **`403 Forbidden`** (blocked by the `X-Origin-Verify` middleware).

## Limitations and Moving to Production

This pattern fits student and Free Tier projects well by taking advantage of CloudFront's **Always Free 1 TB data transfer and 10 million requests/month**, though it carries two limitations:

1. The leg from **CloudFront → EC2** still uses plain **HTTP** (not end-to-end TLS).
2. Running a **single EC2 instance in a Public Subnet** remains a **Single Point of Failure (SPOF)**.

For **Production** workloads, migrate to a **Private Subnet + Application Load Balancer (ALB) with an ACM certificate (Custom Domain) + Auto Scaling + AWS WAF**.

## References

- [CloudFront Custom Origins (EC2)](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistS3AndCustomOrigins.html)
- [Managed Origin Request Policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-origin-request-policies.html)
- [Managed Cache Policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-cache-policies.html)
- [CloudFront Managed Prefix List](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/LocationsOfEdgeServers.html)

`#AWS` `#FCAJ` `#AWSStudyGroup` `#AmazonCloudFront` `#AmazonEC2` `#CloudSecurity`
