---
title: "Event 4"
date: 2026-11-07
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

# **Event 4: First Cloud AI Journey – Weekly Meet Up (24/10)**

**Date:** Saturday, October 24, 2026  
**Time:** 10:30 AM – 12:00 PM (GMT+7)  
**Location:** AWS Vietnam Office, 26th Floor, Bitexco Financial Tower, 02 Hai Trieu Street, Ho Chi Minh City, Vietnam.  
**Role:** Attendee  
**Event Video:** [Watch on YouTube](https://www.youtube.com/watch?v=dJiP5890kTg)

### **Context When I Attended**

By Week 6, our team (**AWSS3nt1n4L**) was already deep into building **ReLoop** on AWS, and I had just published my first technical blog on Amazon S3 Lifecycle two days earlier (22/10). Walking into this Saturday morning meetup on the 26th floor of Bitexco felt completely different from Week 2—now I had real project questions in mind around multi-account permissions, Terraform security, and keeping AI Agents safe and affordable.

### **Speakers**

* **Kiet Tran** – Revve AI  
* **Long Huynh** – Styl Solution  
* **Thinh Nguyen** – Styl Solution  
* **Xuan An** – Leader, AWS Student Builder Group HCMUTE  
* **Khoa Kieu** – Tech Lead, ACB  
* **Nghi Danh** – AWS Community Builder  

### **What Caught My Attention Across the 5 Sessions**

#### **1. Revve AI – Vietnamese Voice-AI Contact Center (~1.8s Latency)**
Watching a live Vietnamese Voice AI conduct an automated screening interview for a Cloud Engineer role—with roughly **1.8 seconds** end-to-end latency—was easily the most impressive live demo I had seen up to that point. It showed me how much real engineering goes into streaming pipelines and latency budgeting rather than just calling an LLM API.

#### **2. AWS Resource Access Manager (RAM) & Multi-Layer Access Control**
As an Information Assurance student, this session clicked immediately. Seeing how enterprises share networking resources across AWS accounts using **AWS RAM**, while pairing **IAM policies** with **Service Control Policies (SCPs)** to enforce hard permission boundaries, gave me a much clearer mental model of least privilege at organizational scale.

#### **3. AWS Pentest with AWS Continuum / Security Agent (Shift-Left Security)**
This was my favorite security talk of the morning. The speakers demonstrated running automated Terraform IaC security scans right inside GitHub/GitLab pull requests—catching misconfigurations before code ever merges—alongside Security Agents simulating real user flows for automated SIT/UAT pentesting. It closely matched the security mindset we later applied when reviewing ReLoop's WAF rules, S3 access restrictions, and IAM roles.

#### **4. Amazon Bedrock AgentCore (MicroVM on EC2 Spot & Layered Memory)**
I appreciated how practical this talk was on cost and architecture: running MicroVM-isolated agent runtimes on **EC2 Spot** to keep compute costs down, and splitting **short-term synchronous session memory** from **long-term asynchronous user memory** so agents stay responsive without bloating every request.

#### **5. Kiro Crew – 24/7 AI Agent for Code Review & Monitoring**
Two engineering details from the Kiro Crew demo stayed in my notes:
* **Context & Token Hygiene:** using **Auto Compact** around 70–90% context-window usage and **Break Down Context** to inspect where tokens actually go.
* **Hard Security Guardrails:** blocking always-on agents from running destructive infrastructure commands or leaking secrets/credentials—an idea that connected directly with why our ReLoop platform pairs Amazon Rekognition OCR with **Bedrock Guardrails** to stop visual prompt injection.

### **How I Connected This Meetup to My Own Work**

* **Directly Relevant to ReLoop & My Major:** Seeing Shift-Left Terraform checks, IAM + SCP boundaries, and AI Guardrails in action reinforced what I focused on during ReLoop's architecture review and security checks in Weeks 8–10.
* **Better Cost & Token Awareness:** The talks on EC2 Spot runtimes, token compaction, and pruning stale memory sharpened how I evaluate the ongoing cost of AI features in cloud architectures.
* **Clear Next Topics to Practice:** I left with a concrete personal study list: AWS Organizations + RAM + SCPs, Terraform security scanning in GitHub Actions, and practical guardrail design for GenAI workloads.

### **Personal Reflection**

Out of all five events, this October 24 meetup gave me the densest dose of real-world engineering—especially for someone combining AWS Cloud with Information Assurance. Sitting together with my friends in the audience, watching live demos, and hearing candid production stories from engineers at Revve AI, Styl Solution, HCMUTE, and ACB made the gap between textbook concepts and enterprise operations crystal clear—and genuinely exciting to bridge.

### **Event Photos**

![FCAJ Weekly Meet Up 24/10 - Photo 1](/images/4-EventParticipated/event4-1.jpg) ![FCAJ Weekly Meet Up 24/10 - Photo 2](/images/4-EventParticipated/event4-2.jpg)
