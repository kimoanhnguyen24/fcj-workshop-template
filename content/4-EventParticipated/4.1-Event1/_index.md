---
title: "Event 1"
date: 2026-12-07
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Event Report “AWS STUDENT COMMUNITY DAY VIETNAM 2026”

### Event Overview

- **Event Name:** AWS STUDENT COMMUNITY DAY VIETNAM 2026

### Event Objectives

- Share practical perspectives on the current IT job market and career growth for students through the **First Cloud AI Journey** program.
- Introduce foundational concepts and the **Defense-in-Depth** mindset, focusing on network and VPC security on AWS.
- Share real-world incident troubleshooting and root-cause analysis methodology (**Prove IT** – causal chain).
- Connect **AWS Cloud Clubs** across universities (HCMUTE, Saigon University - SGU, HUFLIT, etc.) to share experiences and learn together.

### Speakers

- **Anh Nguyễn Gia Hưng** – AWS Representative / First Cloud AI Journey Community Lead
- **Anh Kha** – Security Practitioner (Cloud & Network Security on AWS)
- **Hồ Đặng Thái Duy** – AWS Cloud Club Representative, HCMUTE (UTE)
- **Trương Gia Học & Lương Cẩm Đoàn** – AWS Cloud Club Representatives, Saigon University (SGU)
- **Trung Kiên & Nghị** – AWS Cloud Club Representatives, HUFLIT
- **Trần Đoàn Công Lý & Lê Ngọc Thi** – Student Community Representatives

### Main Content Learned

#### IT Job Market Reality & First Cloud AI Journey (Anh Gia Hưng)

- **Competitive Hiring Landscape:** Technology evolves rapidly, and expectations for interns and freshers are increasingly strict. A ~120-employee company may have only ~4 junior/fresher openings while receiving ~1,000 student applications.
- **A Degree Is Only the Baseline:** Passing university courses or holding a degree is no longer a competitive advantage. Employers care about what you can **build**, what problems you can **solve**, and who knows about your work.
- **Role of First Cloud AI Journey:** Goes beyond theory by giving students opportunities to build real products and showcase them to businesses, encouraging students to aim for the top 0.5% among ~70,000 IT graduates each year.

#### Cloud & Network Security on AWS (Anh Kha)

- **Root Causes of Security Risks:** Most security vulnerabilities originate from **human factors** (such as misconfigurations) and increasingly from **AI** when given excessive permissions without proper guardrails.
- **4 Modern Technology Pillars:** Data, Cloud (large enterprises now run roughly 70–80% of workloads on the cloud), AI, and Automation.
- **Why Network Security Comes First:** Whenever deploying a cloud system, networking (VPC, routing, internet connectivity) is the very first layer that must be configured.
- **Multi-Layer Defense-in-Depth Model:**
  - **Edge Layer** → **Network Layer** → **Application Layer** → **Inspection** → **Monitoring**.
  - Core principles: **System isolation**, **Risk control**, and **Continuous inspection**.
- **AWS Security Services Covered:**
  - **Amazon VPC:** Isolated virtual network foundation.
  - **Security Groups & Network ACLs:** Stateful instance-level and stateless subnet-level traffic filtering.
  - **Route Tables / Transit Gateway (TGW):** Controlling routing and segmenting traffic across VPCs.
  - **AWS Network Firewall:** Managed network-layer firewall for deep packet inspection and filtering.
  - **AWS WAF / AWS Shield:** Protecting web applications and mitigating DDoS attacks at the edge/application layer.
  - **Route 53 Resolver DNS Firewall:** Filtering and blocking malicious outbound DNS queries.

#### University Sharing: Community Cloud Overview (Hồ Đặng Thái Duy – UTE)

- **Overview of Community Cloud & Partners:**
  - Introduced the student Cloud community ecosystem and how it bridges universities, communities, and industry.
  - Highlighted key partners: **First AWS** and the **IT Faculty Community Alliance** (Liên minh cộng đồng Khoa CNTT).
- **8 Highlighted Events:** Reviewed 8 notable events organized for students, covering cloud fundamentals through hands-on practice.
- **From Opportunity to Growth:**
  - Shared personal reflections through *"Hành trình sang sông"* and *"Một bước đi của mình"*—emphasizing how stepping forward into community activities drives personal and professional growth.
- **Join & Learn Together:**
  - Encouraged students to **participate in events**, **join the community**, and maximize the **value gained from participation** (practical knowledge, mentorship, and peer support).

#### University Sharing: Prove IT & Root Cause Analysis (Trương Gia Học & Lương Cẩm Đoàn – SGU)

- **Round 1 – Let's see our journey:**
  - Opened with a real-world **Outlook incident** to illustrate how an apparently simple issue can impact operations.
  - Introduced **What is Prove IT**: a structured approach to proving and tracing issues using concrete evidence.
  - **Core Concept – Causal Chain (Chuỗi nhân quả):** Tracing cause-and-effect links step by step to distinguish *symptoms* from the *root cause*.
  - Shared lessons from **Our first report, before Arena Day**, covering how the team prepared their first technical report and what they learned before Arena Day.
- **Round 2 – Find the cause:**
  - Walked through the investigation process of narrowing down and isolating the true root cause.
- **Summary:**
  - Consolidated takeaways on causal-chain thinking, evidence gathering, and clear incident reporting.

#### University Sharing: 3-Year Journey of HUFLIT Club & Community Exchange

- **3-Year Journey of HUFLIT Club (Trung Kiên & Nghị):**
  - Looked back on 3 years of building and sustaining the HUFLIT club, from early team formation and internal sharing sessions to keeping the community active across student cohorts.
- **Sharing from Trần Đoàn Công Lý & Lê Ngọc Thi:**
  - Added perspectives on collaboration among university Cloud Clubs and continuous learning within the AWS community.

### What I Learned

#### Security & Operations Mindset

- **Defense-in-Depth:** Never rely on a single control; design security across edge, network, application, inspection, and monitoring layers.
- **Human Factor:** Because most risks stem from human (or unguarded AI) misconfiguration, **risk control** and **continuous inspection** are essential.
- **Causal Chain Thinking:** Trace backwards from symptoms to the true root cause when investigating incidents (as demonstrated in Prove IT and the Outlook incident).

#### Technical Architecture on AWS

- **VPC & System Isolation:** Understood the foundational role of VPC, Route Tables, and Transit Gateway (TGW) in isolating workloads and controlling traffic flow.
- **Layered Network Controls:** Distinguished the roles of Security Groups, Network ACLs, Network Firewall, WAF/Shield, and DNS Firewall across different layers.

#### Career & Community Orientation

- **Build Real Products:** Degrees alone are insufficient; building tangible projects and solving real problems is what creates a competitive edge.
- **Community Value:** Engaging with AWS Cloud Clubs (UTE, SGU, HUFLIT) and First Cloud AI Journey provides mentorship, practical insights, and peer motivation.

### Application to Work

- **Review AWS Network Architecture:** Apply system isolation principles when designing VPCs, tightening Security Groups, Network ACLs, and Route Tables in internship labs and projects.
- **Strengthen Inspection & Monitoring:** Build the habit of continuously verifying security configurations to prevent human misconfiguration.
- **Apply Causal Chain Debugging:** When encountering system or service errors, trace the causal chain (Prove IT) and document clear findings instead of applying quick workarounds.
- **Stay Active in the Community:** Continue participating in First Cloud AI Journey and AWS Cloud Club events to keep learning and practicing.

### Event Experience

Attending this AWS Cloud Community and University Sharing event was an insightful and motivating experience that strengthened both my AWS security foundation and my career perspective. Key highlights from my experience include:

#### Learning from Experienced Speakers
- **Anh Gia Hưng** gave an honest view of the competitive IT job market and why students must focus on real-world problem-solving.
- **Anh Kha** structured AWS network security clearly, connecting core security principles directly to specific AWS services.

#### Practical Technical Insights
- Visualized how multi-layer protection works on AWS: from the **edge** (WAF/Shield, DNS Firewall) to the **network** (VPC, NACLs, Route Tables/TGW, Network Firewall), **application** (Security Groups), and **inspection & monitoring**.
- Learned the **Prove IT** incident analysis approach and **causal chain** concept through the Outlook incident case study.

#### Connecting with University Cloud Clubs
- Heard diverse stories from student leaders: the **Community Cloud** model and 8 highlighted events at **UTE** (Hồ Đặng Thái Duy), **Prove IT** at **Saigon University** (Trương Gia Học & Lương Cẩm Đoàn), the **3-year journey of HUFLIT Club** (Trung Kiên & Nghị), and insights from **Trần Đoàn Công Lý & Lê Ngọc Thi**.
- Experienced the *"Join and learn together"* spirit across university Cloud Clubs.

#### Key Takeaways
- Cloud security starts with a solid network foundation (VPC), multi-layer defense, system isolation, and continuous inspection.
- Effective troubleshooting requires finding the root cause via causal chains rather than treating surface symptoms.
- Proactive community participation and building real products turn opportunities into real growth.

#### Event Photos

![AWS Student Community Day Vietnam 2026 - Photo 1](/images/4-Event/4.1-Event1/Event1.jpg)

![AWS Student Community Day Vietnam 2026 - Photo 2](/images/4-Event/4.1-Event1/Event2.jpg)

> Overall, the event not only strengthened my technical knowledge of AWS security and incident analysis, but also motivated me to stay proactive, keep building, and engage more deeply with the AWS community in Vietnam.

### Lessons Learned 

- **Technical:** Cloud security on AWS must start from the network foundation (VPC) with a **Defense-in-Depth** mindset (edge, network, application, inspection, monitoring), combining system isolation, risk control, and continuous inspection.
- **Incident Analysis:** Applying **causal-chain analysis (Prove IT)** helps identify the true root cause instead of only treating surface symptoms.
- **Career & Community:** A degree is only the baseline; students need to build real products, sharpen problem-solving skills, and actively engage in communities (First Cloud AI Journey, AWS Cloud Clubs) to grow.
