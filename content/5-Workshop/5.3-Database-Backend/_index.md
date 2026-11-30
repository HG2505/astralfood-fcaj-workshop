---
title: "VPC, RDS, EC2 & CloudFront WAF"
date: 2026-12-07
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

#### 1. Configure VPC Security Groups & Amazon RDS PostgreSQL

1. Create Security Group **`astralfood-ec2-sg`**: allow Inbound TCP **`8000`** (Backend API) and restrict TCP **`22`** (SSH) to admin IPs.
2. Create Security Group **`astralfood-rds-sg`**: allow Inbound TCP **`5432`** (PostgreSQL) **exclusively from `astralfood-ec2-sg`** (plus temporary admin IP during schema seeding).
3. Launch **Amazon RDS PostgreSQL 18.3**:
   - DB Identifier: `astralfood-db` | Engine: PostgreSQL 18.3
   - Instance class: **`db.t4g.micro`** (Free Tier) | Deployment: **Single-AZ**
   - DB Name: `astralfood_db` | Enforce SSL (`sslmode=require`).

#### 2. 7-Table Prisma Schema & Database Seeding

`backend/prisma/schema.prisma` defines 7 normalized relational tables enforcing ACID transactions:
- `users`: Accounts across `CUSTOMER | MERCHANT | ADMIN` with `bcrypt` hashes.
- `stores`: Store details, `category_tag`, real averaged `rating` (default `0`), and `is_active` approval flag (default `false` for new Merchant submissions).
- `categories` & `products`: Store menu categories and items with `is_available`.
- `orders` & `order_items`: ACID order records, voucher totals, `invoice_s3_url`, and snapshot item prices.
- `reviews`: Unique `order_id` (`@unique`) ensuring one verified `1–5` star review per `COMPLETED` order.

Clone the repository and synchronize the schema + realistic HCMC seed data (6 stores, 25 products, 31 S3 images):

```bash
git clone https://github.com/KiroYHR/astral-food.git
cd astral-food/backend
npm install
```

Create `backend/.env` (using your own non-committed credentials):

```env
PORT=8000
NODE_ENV=production
API_PREFIX=/api/v1
JWT_SECRET=<YOUR_STRONG_JWT_SECRET>
JWT_EXPIRES_IN=7d
DATABASE_URL="postgresql://astralfood_admin:<DB_PASSWORD>@<RDS_ENDPOINT>:5432/astralfood_db?schema=public&sslmode=require"
AWS_REGION=ap-southeast-1
AWS_ACCESS_KEY_ID=<YOUR_AWS_ACCESS_KEY>
AWS_SECRET_ACCESS_KEY=<YOUR_AWS_SECRET_KEY>
S3_BUCKET_MEDIA=astralfood-media-<ACCOUNT_ID>
SQS_ORDER_QUEUE_URL=https://sqs.ap-southeast-1.amazonaws.com/<ACCOUNT_ID>/astralfood-orders-queue
GEMINI_API_KEY=<YOUR_GEMINI_API_KEY>
```

Push the schema to RDS, generate Prisma Client, compile TypeScript, and seed RDS + S3:

```bash
npx prisma db push
npx prisma generate
npm run build
npm run seed
```

#### 3. Deploy Backend on Amazon EC2 (`t3.micro`) with PM2

1. Launch an Ubuntu **Amazon EC2 `t3.micro`** instance attached to `astralfood-ec2-sg`.
2. Install Node.js 20+ and **PM2** for 24/7 auto-restarting service execution:

```bash
npm install -g pm2
cd ~/astral-food/backend
npx prisma generate && npm run build
pm2 start dist/server.js --name astralfood-backend
pm2 startup systemd
pm2 save
```

#### 4. Wrap EC2 in HTTPS & Edge Firewall via CloudFront + AWS WAF

Because the React frontend is served over HTTPS while EC2 listens on HTTP Port `8000`, browsers block direct HTTP calls as **Mixed Content**. Create a **CloudFront Distribution (`astralfood-backend-cdn`)**:
1. **Origin domain:** EC2 public DNS, Protocol **HTTP only**, HTTP Port **`8000`**.
2. **Cache behavior:** Allow **`GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE`**; Cache policy **`CachingDisabled`**; Origin request policy **`AllViewer`** (forwards `Authorization` JWT headers and query parameters).
3. **WAF Protection:** Enable the **AWS WAF Free Plan** at the CloudFront edge to filter common web exploits at zero incremental cost.

![Amazon RDS PostgreSQL Connectivity & Security Console](/images/5-Workshop/rds-postgresql-console.png)
*Figure 5.3a: Amazon RDS Console (`astralfood-db`) showing Endpoint, Port `5432`, VPC Subnets, and Security Group `astralfood-rds-sg`.*

![CloudFront Custom Origin HTTP Port 8000 Configuration](/images/5-Workshop/cloudfront-backend-origin.png)
*Figure 5.3b: Amazon CloudFront (`astralfood-backend-cdn`) Custom Origin pointing to EC2 Public DNS over HTTP Port `8000`.*

![CloudFront + WAF HTTPS Wrapper Architecture for EC2 Backend](/images/5-Workshop/cloudfront-waf-ec2-architecture.png)
*Figure 5.3c: Edge HTTPS termination and WAF security architecture in front of the EC2 Backend.*
