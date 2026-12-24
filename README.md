<div align="center">

<!-- Dark Cloud Header Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:090E1A,55:0F172A,100:0369A1&height=180&section=header&text=Shweta%20Jaiswal&fontSize=44&fontColor=F1F5F9&fontAlignY=38&desc=Cloud%20%26%20Infrastructure%20Engineer%20%7C%20AWS%20%E2%80%A2%20Terraform%20%E2%80%A2%20Docker%20%E2%80%A2%20CI%2FCD&descAlignY=63&descSize=16&descColor=38BDF8&animation=fadeIn" alt="Shweta Jaiswal — Cloud & Infrastructure Engineer" width="100%" />

<!-- Terminal Typing Line -->
<a href="https://github.com/2004shweta">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=19&duration=2600&pause=900&color=38BDF8&background=090E1A&center=true&vCenter=true&width=760&height=48&lines=shweta%40aws-cloud%3A~%24+terraform+validate+%26%26+docker+compose+up+-d;provisioning+AWS+infra+%E2%80%A2+shipping+non-root+containers;automating+CI%2FCD+pipelines+%E2%80%A2+exploring+Kubernetes+%26+EKS" alt="Dark cloud terminal typing banner" />
</a>

<br/>

![Status](https://img.shields.io/badge/OPEN_TO_WORK-CLOUD_%7C_DEVOPS_%7C_AI_INFRA-22c55e?style=for-the-badge&labelColor=090e1a)
![Cloud](https://img.shields.io/badge/PRIMARY_CLOUD-AWS-ff9900?style=for-the-badge&labelColor=090e1a&logo=amazonwebservices&logoColor=ff9900)
![Base](https://img.shields.io/badge/BASE-INDIA-38bdf8?style=for-the-badge&labelColor=090e1a)

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-0f172a?style=for-the-badge&logo=vercel&logoColor=38bdf8)](https://shweta-jaiswal.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0f172a?style=for-the-badge&logo=linkedin&logoColor=38bdf8)](https://www.linkedin.com/in/shwetajaiswal2004/)
[![LeetCode](https://img.shields.io/badge/LeetCode_400%2B-0f172a?style=for-the-badge&logo=leetcode&logoColor=ff9900)](https://leetcode.com/u/jaiswalshweta)
[![Email](https://img.shields.io/badge/Email-0f172a?style=for-the-badge&logo=gmail&logoColor=38bdf8)](mailto:jaiswalshweta021@gmail.com)

</div>

---

```yaml
# shweta@aws-cloud:~$ cat profile.yaml
engineer: Shweta Jaiswal
role_target: Cloud Engineer | DevOps Engineer | AI Infrastructure
education: B.Tech, Computer Science & Engineering (2022–2026) · Lovely Professional University
location: India (open to entry-level opportunities)
core_focus:
  - AWS Compute, Storage & Networking (EC2, VPC, IAM, S3, ECR, EBS)
  - Infrastructure as Code (Terraform modules & PR validation)
  - Containers & Delivery (Docker, Compose, GitHub Actions, self-hosted runners)
  - Cloud-Native Backend & AI Systems (Spring Boot, FastAPI, Hybrid RAG)
currently_building:
  - Kubernetes / AWS EKS workloads & GitOps workflows
  - AWS Certified Solutions Architect – Associate (SAA-C03)
  - Production hardening (HTTPS/ALB, Secrets Manager, observability)
```

> I turn backend and AI applications into **reproducible, containerized cloud systems**—connecting AWS compute, IAM, Docker, CI/CD pipelines, and Terraform from commit to deployment.

---

## ☁️ Cloud Architecture Snapshot

```text
  ┌─────────────────────────────────────────────────────────────────────┐
  │  [1] CONTAINERIZED DELIVERY PIPELINE              ● DEPLOYED (AWS)  │
  └─────────────────────────────────────────────────────────────────────┘
     git push main
          │
          ▼
     GitHub Actions (CI) ──► Build & Test (Maven / Pytest)
          │
          ▼
     Amazon ECR ───────────► Multi-stage, non-root Docker images
          │
          ▼
     AWS EC2 (Ubuntu) ─────► Self-hosted runner · IAM role (no keys)
          │                  Docker Compose · /api/v1/health gate
          ├──► Payment Service     (Spring Boot · Postgres · Redis · MQ)
          └──► Hybrid RAG Platform (FastAPI · pgvector · SSE streaming)


  ┌─────────────────────────────────────────────────────────────────────┐
  │  [2] INFRASTRUCTURE AS CODE WORKFLOW               ◐ CI VALIDATED   │
  └─────────────────────────────────────────────────────────────────────┘
     Terraform (modules/vpc) ──► Pull Request
          │
          ▼
     GitHub Actions ───────────► terraform fmt -check -recursive
                                 terraform init -backend=false
                                 terraform validate
     Scope: VPC · IGW · Public/Private Subnets · Route Tables · Web SG
```

---

## 🏗️ Featured Cloud & Backend Systems

### 01 · [Payment Service — CI/CD & AWS Deployment](https://github.com/2004shweta/payment-service-production) &nbsp; ![Deployed](https://img.shields.io/badge/AWS_EC2_%2B_ECR-22c55e?style=flat-square&labelColor=090e1a)
`Java 17` `Spring Boot` `PostgreSQL` `Redis` `RabbitMQ` `Docker` `GitHub Actions` `ECR` `EC2` `IAM`

- Automated **CI/CD pipeline** using a **self-hosted GitHub Actions runner on EC2**, pulling images from **Amazon ECR** and deploying via `docker-compose.aws.yml`.
- **Hardened container runtime:** multi-stage Dockerfile running as non-root (`USER spring:spring`) with an automated post-deploy health gate (`GET /api/v1/health`).
- Keyless **AWS IAM instance role** auth on EC2, idempotent REST APIs, Redis caching, RabbitMQ async messaging, and Testcontainers integration tests.

---

### 02 · [Enterprise AI Knowledge Platform — Hybrid RAG](https://github.com/2004shweta/enterprise-ai-knowledge-platform) &nbsp; ![Deployed](https://img.shields.io/badge/AWS_EC2-22c55e?style=flat-square&labelColor=090e1a)
`Python` `FastAPI` `LangGraph` `LangChain` `PostgreSQL` `pgvector` `Docker` `EC2` `S3` `Lambda` `GitHub Actions`

- **Hybrid retrieval pipeline** combining **BM25 keyword search** + **dense vector search (`pgvector`)** with result fusion and **cross-encoder reranking** prior to LLM generation.
- Production backend features: **JWT auth & access control**, **SSE streaming**, rate limiting, query caching, conversation history, **Alembic** migrations, and **Langfuse** tracing.
- Containerized FastAPI + `pgvector` stack deployed on **AWS EC2**, with an S3 ingestion trigger (`lambda/s3_ingest_trigger.py`) and **GitHub Actions CI**.

---

### 03 · [AWS Terraform Infrastructure — Modular VPC](https://github.com/2004shweta/aws-terraform-infrastructure) &nbsp; ![Validated](https://img.shields.io/badge/CI_VALIDATED-38bdf8?style=flat-square&labelColor=090e1a)
`Terraform` `HCL` `AWS VPC` `Subnets` `Route Tables` `Security Groups` `GitHub Actions`

- Reusable `modules/vpc` module modeling a segmented network: **VPC, Internet Gateway, public/private subnets, route tables, and a web security group** (no open SSH).
- Automated **GitHub Actions validation pipeline** running `terraform fmt -check -recursive`, `init -backend=false`, and `validate` on every PR and push.
- *Status: IaC design & CI validation exercise (not provisioned to live AWS yet).*

---

### 04 · [Cloud Engineering Portfolio](https://github.com/2004shweta/my-portfolio) · [Live Site ↗](https://shweta-jaiswal.vercel.app/) &nbsp; ![Live](https://img.shields.io/badge/LIVE_SITE-ff9900?style=flat-square&labelColor=090e1a)
`React` `Vite` `JavaScript` `CSS`

- Responsive personal portfolio showcasing cloud projects, technical skills, credentials, and engineering progress.

---

## ⚙️ Tech Stack

<div align="center">

| Domain | Technologies |
| :--- | :--- |
| **Cloud (AWS)** | ![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white) ![EC2](https://img.shields.io/badge/EC2-0f172a?style=flat-square) ![VPC](https://img.shields.io/badge/VPC-0f172a?style=flat-square) ![IAM](https://img.shields.io/badge/IAM-0f172a?style=flat-square) ![S3](https://img.shields.io/badge/S3-0f172a?style=flat-square) ![ECR](https://img.shields.io/badge/ECR-0f172a?style=flat-square) ![EBS](https://img.shields.io/badge/EBS-0f172a?style=flat-square) |
| **IaC & CI/CD** | ![Terraform](https://img.shields.io/badge/Terraform-0f172a?style=flat-square&logo=terraform&logoColor=a78bfa) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-0f172a?style=flat-square&logo=githubactions&logoColor=38bdf8) ![Git](https://img.shields.io/badge/Git-0f172a?style=flat-square&logo=git&logoColor=F05032) |
| **Containers & OS** | ![Docker](https://img.shields.io/badge/Docker-0f172a?style=flat-square&logo=docker&logoColor=2496ED) ![Compose](https://img.shields.io/badge/Docker_Compose-0f172a?style=flat-square&logo=docker&logoColor=38bdf8) ![Ubuntu](https://img.shields.io/badge/Ubuntu_Linux-0f172a?style=flat-square&logo=ubuntu&logoColor=E95420) ![Bash](https://img.shields.io/badge/Bash-0f172a?style=flat-square&logo=gnubash&logoColor=22c55e) |
| **Backend & Languages** | ![Java](https://img.shields.io/badge/Java_17-0f172a?style=flat-square&logo=openjdk&logoColor=f97316) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-0f172a?style=flat-square&logo=springboot&logoColor=6DB33F) ![Python](https://img.shields.io/badge/Python-0f172a?style=flat-square&logo=python&logoColor=38bdf8) ![FastAPI](https://img.shields.io/badge/FastAPI-0f172a?style=flat-square&logo=fastapi&logoColor=2dd4bf) ![JavaScript](https://img.shields.io/badge/JavaScript-0f172a?style=flat-square&logo=javascript&logoColor=facc15) ![SQL](https://img.shields.io/badge/SQL-0f172a?style=flat-square) |
| **Data, Messaging & AI** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0f172a?style=flat-square&logo=postgresql&logoColor=60a5fa) ![pgvector](https://img.shields.io/badge/pgvector-0f172a?style=flat-square) ![Redis](https://img.shields.io/badge/Redis-0f172a?style=flat-square&logo=redis&logoColor=f87171) ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-0f172a?style=flat-square&logo=rabbitmq&logoColor=FF6600) ![LangGraph](https://img.shields.io/badge/LangGraph_%2F_LangChain-0f172a?style=flat-square&logo=langchain&logoColor=38bdf8) |
| **Exploring Next** | ![Kubernetes](https://img.shields.io/badge/Kubernetes-0f172a?style=flat-square&logo=kubernetes&logoColor=326CE5) ![EKS](https://img.shields.io/badge/AWS_EKS-0f172a?style=flat-square) ![GitOps](https://img.shields.io/badge/GitOps-0f172a?style=flat-square) ![MLOps](https://img.shields.io/badge/MLOps-0f172a?style=flat-square) |

</div>

---

## 📜 Credentials & Track Record

```bash
shweta@aws-cloud:~$ ls -la ./credentials
[IN_PROGRESS]  aws-solutions-architect-associate   # SAA-C03 certification prep
[COMPLETED]    nptel-cloud-computing-concepts      # Cloud fundamentals
[COMPLETED]    postman-api-student-expert          # REST API workflows
[TOP_1%]       gssoc-2024                          # GirlScript Summer of Code (28,000+ participants)
[400+_SOLVED]  leetcode-dsa                        # Consistent problem-solving
```

---

## 🗺️ Engineering Roadmap

```text
[ ] Remote Terraform state (S3 + locking) & live VPC provisioning
[ ] Kubernetes & AWS EKS deployments for containerized microservices
[ ] Production hardening: HTTPS/ALB, AWS Secrets Manager & centralized logs
[ ] Observability (Prometheus + Grafana) & RAG evaluation metrics (Recall@K / MRR)
```

---

<div align="center">

**Let's connect on Cloud, DevOps, Infrastructure, and AI Systems.**

[![LinkedIn](https://img.shields.io/badge/CONNECT_ON_LINKEDIN-090e1a?style=for-the-badge&logo=linkedin&logoColor=38bdf8)](https://www.linkedin.com/in/shwetajaiswal2004/)
[![Email](https://img.shields.io/badge/SEND_AN_EMAIL-090e1a?style=for-the-badge&logo=gmail&logoColor=ff9900)](mailto:jaiswalshweta021@gmail.com)
[![Portfolio](https://img.shields.io/badge/VIEW_PORTFOLIO-090e1a?style=for-the-badge&logo=vercel&logoColor=22c55e)](https://shweta-jaiswal.vercel.app/)

`shweta@aws-cloud:~$ echo "Automate everything. Verify with health checks. Keep shipping."`

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0369A1,45:0F172A,100:090E1A&height=95&section=footer" alt="Dark cloud footer wave" width="100%" />

</div>
