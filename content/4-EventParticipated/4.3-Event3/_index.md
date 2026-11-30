---
title: "Event 3"
date: 2026-10-02
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Summary Report: “Fireside Chat with Dr. Werner Vogels”

- **Event Name:** Fireside Chat with Dr. Werner Vogels
- **Date & Time:** Friday, October 2, 2026
- **Location:** AWS Vietnam Office — 26th Floor, Bitexco Financial Tower, 02 Hai Trieu Street, Ho Chi Minh City
- **Speakers & Moderators:**
  - **Dr. Werner Vogels** – CTO, Amazon.com
  - **Nguyễn Gia Hưng** – Solutions Architect Manager, AWS Vietnam
  - **My Nguyen** – Sr. Prototyping Architect, AWS Vietnam
- **Role:** Attendee

### Event Objectives

An intimate **Fireside Chat** hosted at the AWS Vietnam office (Bitexco Financial Tower) for the builder community and **First Cloud AI Journey (FCAJ)** interns, offering direct insights into cloud architecture, artificial intelligence, and engineering culture from **Dr. Werner Vogels** alongside **AWS Vietnam** technical leaders (**Nguyễn Gia Hưng** and **My Nguyen**).

### Key Discussion Highlights

- **Reliable & Cost-Aware Cloud Design (*Frugal Architecture* & *Evolutionary Architecture*):** Treating cost as a core non-functional requirement alongside reliability and keeping architectures adaptable enough to evolve as traffic and business needs grow.
- **Applying AI / Generative AI for Real Customer Value:** Discussing how AI tools empower software engineers to iterate faster, automate repetitive tasks, and solve concrete end-user problems.
- **Continuous Learning, Rapid Prototyping & *Customer Obsession* (*"Now Go Build"*):** Encouraging young builders to ship real working software, learn from production feedback, and keep iterating with discipline.

### Key Takeaways & Lessons Learned

- System architecture should always tie closely to **cost discipline** and **operational stability**, especially in early product stages.
- Technical choices must start from **real user problems** rather than over-engineering for appearances.
- Rely on **real measurements** (cost, latency, logs) and **evolve architecture iteratively across stages** instead of over-optimizing prematurely on day one.

### Application to the Internship Project (AstralFood)

Our team directly applied this lean, **cost-aware architecture** mindset to **AstralFood** within Free Tier and student budget constraints:

- Wrapping HTTPS for the EC2 backend API using **Amazon CloudFront** instead of provisioning a fixed-cost ALB.
- Offloading heavy post-order jobs (generating lightweight ~6.5 KB watermarked PDFs via PDFKit and sending confirmation emails) to **Amazon SQS + AWS Lambda** to keep EC2 checkout responses fast.
- Monitoring real execution behavior via **Amazon CloudWatch Logs** and enforcing spend visibility with **AWS Budgets**.

### Personal Experience at the Event

Attending an intimate Fireside Chat with **Amazon's CTO** alongside **AWS Vietnam Solutions Architects and Prototyping Architects** right inside the Bitexco 26th-floor event space was one of the most memorable highlights of my FCAJ internship. The candid, down-to-earth discussion sparked lasting motivation and reinforced the *"Now Go Build"* spirit throughout the rest of our project delivery.

### Event Photos

![Check-in at Fireside Chat with Dr. Werner Vogels on October 2, 2026 at the AWS Vietnam office](/images/4-EventParticipated/event3-fireside-chat-werner-1.jpg)

![Fireside Chat atmosphere with the First Cloud AI Journey community on the 26th floor of Bitexco Financial Tower](/images/4-EventParticipated/event3-fireside-chat-werner-2.jpg)
