---
title: "Event 3"
date: 2026-12-12
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Event Report “CLOUD MASTERY x FCAJ: Real-World CloudOps Mindset”

### Event Overview

- **Event Name:** CLOUD MASTERY x FCAJ – Real-World CloudOps Mindset (concluding the Cloud Mastery series covering *AI in Enterprise* and *CloudOps*)
- **Date:** December 12, 2026
- **Location:** 26th Floor, Bitexco Financial Tower, Ho Chi Minh City
- **Co-Organizers:** **FPT University** in collaboration with **First Cloud AI Journey (FCAJ – AWS Study Group)**

### Event Objectives

- Equip students with a **production-grade CloudOps mindset**, spanning code security, autonomous operations, multi-account enterprise networking, and high-availability resilience during infrastructure failures.
- Bridge the gap between academic theory and real-world enterprise challenges — such as operational bottlenecks, banking-grade network isolation, and "gray failures" that can bring down Multi-AZ architectures.
- Connect **FPT University** students, **First Cloud AI Journey (FCAJ)** members, and industry cloud engineers through technical deep-dives and collaborative team activities.

### Speakers & Host

- **MC Xuân An** – Event Host & Moderator
- **Anh Duy Khánh** (*NAB – National Australia Bank*) – Speaker, Session 1
- **Phúc Khang** (*FCAJ Member*) – Speaker, Session 2
- **Anh Lê Lực** (*LPC Co., Ltd*) & **Anh Duy Khiêm** (*Styl Solutions*) – Co-Speakers, Session 3
- **Anh Đỗ Hoàng Hiếu** (*LPC Co., Ltd*) – Speaker, Session 4

### Main Content Learned

#### Session 1: From Secure Code to Safe Release (Anh Duy Khánh – NAB)

- **Enterprise CloudOps Landscape:** In large-scale enterprise and banking environments, rapid feature delivery must go hand in hand with strict security compliance and zero-downtime reliability.
- **Shift-Left Security (DevSecOps):**
  - Rather than deferring security checks until late-stage QA or post-deployment audits, vulnerability detection is shifted directly into the developer workflow and early CI stages.
  - Integrating automated security scanning tools such as **Snyk** enables continuous detection of source code vulnerabilities (SAST), insecure open-source dependencies (SCA), and infrastructure misconfigurations before code is merged, drastically lowering remediation costs and production risk.
- **Zero-Downtime Deployment & Progressive Delivery Strategies:**
  - **Rolling Deployment:** Gradually replaces old instances/tasks with new ones in batches — resource-efficient, though rollbacks take longer if issues surface mid-rollout.
  - **Blue/Green Deployment:** Maintains two identical environments (Blue serving live traffic, Green running the new version), enabling instant traffic cutover after validation and near-instant rollback if anomalies appear.
  - **Canary Release:** Routes a small percentage of live user traffic (e.g., 5% → 20% → 100%) to the new release while monitoring error rates and latency metrics before full rollout.
  - **Feature Flags (Feature Toggles):** Decouples **code deployment** from **feature release**, allowing operations teams to disable a faulty feature instantly in production without rebuilding or redeploying the application.

#### Session 2: Build, Heal, Break – The Journey Toward Autonomous Cloud Operations on AWS (Phúc Khang – FCAJ Member)

- **Solving the CloudOps Bottleneck:** As engineering teams scale, traditional ticket-based manual provisioning and incident handling turn the CloudOps team into an organizational bottleneck.
- **End-to-End Operational Automation Across Three Pillars:**
  - **Build (Self-Service Developer Platform & Ephemeral Environments):** Uses **Backstage** as an Internal Developer Platform (IDP) with standardized, security-compliant Golden Paths, combined with automated **per-Pull-Request ephemeral environments** that spin up for testing and tear down automatically on PR closure to accelerate delivery and eliminate idle cloud spend.
  - **Break (Controlled Chaos Engineering):** Uses **AWS Fault Injection Service (AWS FIS)** to proactively inject controlled faults (network latency, instance termination, CPU/memory stress) with strict blast-radius boundaries and automated stop conditions — uncovering hidden weaknesses before real outages happen.
  - **Heal (Closed-Loop Self-Healing & Agentic Ops):** Pairs observability signals (CloudWatch Alarms, EventBridge) with automated remediation runbooks (SSM Automation, AWS Lambda) to detect, isolate, and recover workloads automatically, paving the way toward **Autonomous / Agentic Cloud Operations**.

#### Session 3: VPC Peering & Transit Gateway – Connecting the Sky (Anh Lê Lực – LPC Co., Ltd & Anh Duy Khiêm – Styl Solutions)

- **Banking-Grade Multi-Account Network Segmentation:** Financial institutions enforce strict multi-account isolation across environments (Production, Staging) and functions (Security, Shared Services, Core Workloads) to contain blast radius and meet regulatory requirements.
- **VPC Peering vs. AWS Transit Gateway Trade-offs:**
  - **VPC Peering:** Direct point-to-point (1-to-1), non-transitive connectivity between two VPCs with low latency and no hourly attachment fee (only data transfer charges). Ideal for a small number of VPCs, but scales poorly into a complex $N(N-1)/2$ mesh as VPC count grows.
  - **AWS Transit Gateway (TGW):** Acts as a central **Hub-and-Spoke** cloud router connecting dozens or hundreds of VPCs and on-premises networks through a single management point, supporting multiple isolated TGW route tables for fine-grained segmentation.
- **Centralized Inspection VPC & Hybrid Cloud Connectivity:**
  - **Inspection VPC:** Routes inter-VPC (East–West) and egress/ingress (North–South) traffic through a dedicated security inspection VPC (running AWS Network Firewall or virtual appliances) attached to Transit Gateway.
  - **Hybrid Cloud (VPN & Direct Connect):** Combines **AWS Site-to-Site VPN** (rapid setup, encrypted IPsec tunnel over the internet, cost-effective primary or backup link) with **AWS Direct Connect** (dedicated private connectivity with consistent bandwidth and low latency from on-premises data centers), balancing security compliance with attachment and per-GB data processing costs.

#### Session 4: Collapse or Survive – When an Availability Zone (AZ) Goes Down (Anh Đỗ Hoàng Hiếu – LPC Co., Ltd)

- **Why "Textbook" Multi-AZ Architectures Still Fail in Production:** Even workloads deployed across multiple AZs can suffer cascading outages due to hidden cross-AZ dependencies, shallow health checks, or insufficient standby capacity when traffic shifts away from a failing zone.
- **Understanding Gray Failures:**
  - Unlike a clean hard failure where instances stop responding completely, a **Gray Failure** involves partial degradation — intermittent packet loss, elevated latency, or a broken downstream dependency inside an AZ while basic `/health` checks continue returning `200 OK`.
  - Due to *differential observability* (dashboards appear healthy while real user requests time out), load balancers keep sending traffic into the impaired AZ, triggering system-wide exhaustion.
- **Core Reliability Metrics (SLO, RTO, RPO):**
  - **SLO (Service Level Objective):** Measurable targets for service availability and latency (e.g., 99.9% success rate, p95 latency < 2s).
  - **RTO (Recovery Time Objective):** Maximum acceptable time to restore service functionality after an disruption.
  - **RPO (Recovery Point Objective):** Maximum tolerable window of data loss during recovery.
- **Static Stability & Rapid Mitigation with ARC Zonal Shift:**
  - **Static Stability:** Provisioning sufficient pre-warmed capacity across remaining AZs and maintaining zonal independence so the data plane survives an AZ outage without relying on control-plane autoscaling or emergency reconfiguration mid-incident.
  - **Amazon Application Recovery Controller (ARC) – Zonal Shift:** Enables operators to immediately shift traffic away from a degraded AZ on integrated load balancers (or automatically via Zonal Autoshift), prioritizing rapid service recovery (minimizing RTO) before conducting root-cause investigation.

#### Interactive Highlight: “Co-op Boss Raid” Game

- The technical sessions concluded with an energetic real-time multiplayer quiz battle — **"Đồng Lòng Diệt Boss" (Co-op Boss Raid)** — built in-house by the FCAJ engineering team.
- Nearly **200 students** collaborated live to answer challenging CloudOps scenario questions drawn from all four sessions to defeat the Boss together, turning technical review into an unforgettable team experience and celebrating the Top 5 highest-scoring participants.

### What I Learned

#### DevSecOps & Autonomous Operations Mindset

- **Shift-Left Security & Progressive Delivery:** Security checks belong directly in early coding and CI stages (e.g., Snyk scanning), while production releases should minimize blast radius through Blue/Green, Canary, and Feature Flag strategies.
- **Moving Toward Autonomous CloudOps:** Combining developer self-service platforms (Backstage, per-PR ephemeral environments), controlled Chaos Engineering (AWS FIS), and closed-loop automated remediation frees operations teams from repetitive manual toil.

#### Enterprise Networking & Real-World Resilience

- **Architectural Trade-offs in Multi-VPC Connectivity:** Gained clear criteria for choosing between **VPC Peering** (simple, cost-efficient at small scale) and **AWS Transit Gateway + Inspection VPC** (scalable hub-and-spoke governance for multi-account and hybrid enterprise environments).
- **Designing for Gray Failures:** Multi-AZ deployment alone is not enough; resilient systems require clear **SLOs/RTO/RPO**, **Static Stability**, deep health signals, and rapid traffic evacuation mechanisms such as **ARC Zonal Shift**.

#### Career Readiness & Community Strength

- Gained firsthand insight into how enterprise engineering teams in banking and consulting design, secure, and operate mission-critical AWS workloads.
- Witnessed the builder culture of FCAJ members — both on stage as technical speakers and behind the scenes developing an interactive real-time game platform for nearly 200 concurrent players.

### Application to Work

- **Embed Shift-Left Security in My Internship Project:** Continue enforcing automated secret scanning (`gitleaks`), unit testing (`pytest`), and keyless **GitHub Actions OIDC** authentication in the CI/CD pipeline for our customer review sentiment analysis platform.
- **Define Measurable SLOs & Actionable Observability:** Anchor system monitoring around concrete targets (`/analyze` p95 latency < 2 seconds, 1,000-review CSV batch processing < 1 minute) backed by CloudWatch EMF custom metrics, Metric Math alarms, SQS Dead-Letter Queues (DLQ), and SNS alerts.
- **Test Failure Modes Proactively:** Validate edge and failure scenarios — malformed CSVs routing to DLQ, API throttling (`429`), and broken tests blocking deployment — rather than testing only the happy path.
- **Strengthen Multi-Account Networking Foundations:** Apply the decision framework comparing VPC Peering, Transit Gateway, Inspection VPCs, and Hybrid Cloud links when studying enterprise AWS architectures.

### Event Experience

Attending **CLOUD MASTERY x FCAJ (12/12)** on the 26th floor of Bitexco Financial Tower was an inspiring blend of practical enterprise CloudOps engineering and vibrant student community energy. Key highlights included:

#### Learning from Real-World Enterprise Case Studies
- Speakers from **NAB**, **LPC Co., Ltd**, **Styl Solutions**, and **FCAJ** went far beyond textbook service descriptions, sharing real production lessons on zero-downtime releases, eliminating ops bottlenecks, banking network segmentation, and surviving AZ gray failures.
- **MC Xuân An**'s energetic moderation and the speakers' engaging plot twists kept the entire auditorium focused throughout all four back-to-back morning sessions.

#### Team Spirit in the "Co-op Boss Raid" Finale
- The FCAJ-built multiplayer Boss Raid game brought nearly 200 students together, cheering and collaborating to answer tough CloudOps questions and defeat the Boss as one team.

#### Networking with FPT University Students & FCAJ Builders
- Connected with fellow students from FPT University, FCAJ peers, and dedicated mentors/admins, exchanging practical advice on preparing for Cloud and DevOps engineering roles.

#### Key Takeaways
- Getting an application working is only the starting line; operating it reliably in production requires **early security integration**, **lifecycle automation**, **well-segmented networking**, and **pre-planned resilience against partial infrastructure failures**.

#### Event Photos

![Cloud Mastery x FCAJ - Photo 1](/images/4-Event/4.3-Event3/Event1.jpg)

![Cloud Mastery x FCAJ - Photo 2](/images/4-Event/4.3-Event3/Event2.jpg)

### Lessons Learned

- **DevSecOps & Lifecycle Automation:** Integrating security early (**Shift-Left Security** with Snyk/secret scanning), adopting safe release strategies (Rolling, Blue/Green, Canary, Feature Flags), and automating the **Build – Break – Heal** loop enable both speed and operational stability.
- **Enterprise Networking & High Availability:** Select **VPC Peering** vs. **AWS Transit Gateway** (with Inspection VPC and VPN/Direct Connect) based on multi-account scale and compliance needs; design Multi-AZ systems for **Gray Failures** using clear **SLO/RTO/RPO** targets, **Static Stability**, and **ARC Zonal Shift**.
- **Continuous Growth with the Community:** Exposure to real enterprise problem-solving and active participation in **First Cloud AI Journey** provide invaluable momentum for building a strong Cloud career in the AI era.
