---
title: "Event 4"
date: 2026-10-24
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

# Summary Report: “FCAJ Meetup: Hear, Think, Speak — Building a Vietnamese AI Voice Contact Center on AWS”

- **Event Name:** FCAJ Meetup — Hear, Think, Speak: Building a Vietnamese AI Voice Contact Center on AWS (Revve on AWS)
- **Date:** Saturday, October 24, 2026
- **Location:** AWS Vietnam Office — 26th Floor, Bitexco Financial Tower, 02 Hai Trieu Street, Ho Chi Minh City
- **Speakers / Community:** Revve & First Cloud AI Journey (FCAJ) Community
- **Role:** Attendee

### Event Objectives

A regular FCAJ technical meetup where **Revve** shared practical lessons from building a Vietnamese AI voice contact center on AWS, diving deep into Voice AI architectural trade-offs, call latency tuning, and enterprise security deployment patterns for banking customers.

### Key Technical Highlights

#### 1. Three Ways to Build a Voice Agent (Voice AI 101)

- **Cascade (ASR → LLM → TTS):** Converts speech to text, runs inference via an LLM, and synthesizes speech back; its main advantage is having text in the middle as a control checkpoint for guardrails while letting teams pick dedicated Vietnamese STT and TTS models.
- **Speech-to-Speech (S2S, half duplex):** A single audio-in/audio-out model (such as Amazon Nova 2 Sonic) lowers hop latency and preserves tone, though guardrails are weaker and Vietnamese (`vi-VN`) support is still limited.
- **Full duplex S2S:** Listens and speaks simultaneously over two open streams (such as OpenAI Realtime or Gemini Live), enabling natural backchannels (*"ừ, vâng"*), at the cost of heavy self-hosted GPUs and mostly English-only readiness today.
- **Practical AWS choice for enterprise contact centers:** Today the **Cascade** architecture is the production-ready option (on AWS, combining Amazon Transcribe streaming `vi-VN` + Amazon Bedrock + TTS, or self-hosting Vietnamese STT/TTS models on GPU nodes).

#### 2. Anatomy of One Call (Revve on AWS)

- **End-to-end audio pipeline:** Caller (PSTN / Web) ↔ SIP server (EC2, static IP) ↔ Media server (WebRTC room) ↔ **Voice Agent Worker on Amazon EKS** (`Noise cancel: Krisp` → `VAD + turn detection: Silero, Smart Turn` → `STT self-hosted GPU` → `LLM + flow engine calling Amazon Bedrock over PrivateLink with tools & RAG` → `TTS self-hosted GPU` → audio reply back to Media server).
- **Measured latency and turn-taking metrics:** `0.3 – 1.8s` end-of-turn wait (default Vietnamese endpointing), `~0.47s` LLM time-to-first-token with prompt caching (`+0.3s` per 1k uncached tokens), and `0.3s` caller speech threshold for *barge-in* interruption while short acknowledgments (*"vâng, dạ"*) do not cut off the bot.
- **Post-call processing:** Stores call recordings to **Amazon S3**, produces transcripts, summaries, and automated QC scorecards on every call, and dispatches webhooks to the bank CRM.

#### 3. Single-Region Deployment Inside the Customer's AWS Account

- The entire stack runs inside one AWS Region (Multi-AZ VPC) within the customer's own AWS account, linking back to the bank network (agents, CRM/Core Banking, telecom SIP trunks) via **AWS Direct Connect / Site-to-Site VPN** and **Transit Gateway**.
- Clear tier isolation: edge ingress uses **AWS WAF**, **Application Load Balancer (HTTPS 443)**, **Network Load Balancer (TURN for WebRTC)**, and static-IP **EC2 SIP servers** outside EKS; compute runs on **Amazon EKS** with CPU node groups for Voice Agents plus GPU node groups (**EC2 G4dn – NVIDIA T4** for Retrieval, **EC2 G6 – NVIDIA L4** for STT/TTS); **Amazon Bedrock** is accessed privately via **AWS PrivateLink**; data lives in Private Subnets using **Amazon RDS PostgreSQL 17 Multi-AZ**, **ElastiCache Redis**, and **Amazon S3**, protected with **Secrets Manager**, **AWS KMS**, **CloudWatch**, **Prometheus + Grafana**, and **GuardDuty**.

### Key Takeaways & Lessons Learned

- Understood the engineering rationale behind picking a pragmatic architecture (**Cascade** paired with Vietnamese STT/TTS) over newer end-to-end speech models that lack enterprise guardrails and strong Vietnamese accuracy.
- Saw how core AWS building blocks (Multi-AZ VPC, Private Subnets, PrivateLink, WAF, ALB/NLB, EKS, RDS, Redis, S3, KMS, CloudWatch) fit together cleanly in a low-latency, security-sensitive production workload.
- Applied similar decoupling ideas to the **AstralFood** internship project: separating real-time user requests from asynchronous post-processing (S3 storage, summaries, notifications) and keeping LLM prompts compact with reliable fallbacks.

### Personal Experience & Attendance Proof

The meetup offered concrete production value because the speakers walked straight through real deployment diagrams, measured latency numbers, and architectural reasoning on AWS rather than staying at high-level theory.

![Check-in proof photo at FCAJ Meetup: Hear, Think, Speak at the AWS Vietnam office (October 24, 2026)](/images/4-EventParticipated/event5-fcaj-meetup-checkin.jpg)
