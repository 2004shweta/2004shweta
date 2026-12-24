<div align="center">

<a href="https://github.com/2004shweta">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=26&duration=2800&pause=900&color=C084FC&background=0B0614&center=true&vCenter=true&width=860&height=86&lines=shweta%40aws-cloud%3A~%24+.%2Fintroduce.sh;Cloud+%26+Infrastructure+Engineer+%7C+AWS+%E2%80%A2+IaC;Terraform+%E2%80%A2+Docker+%E2%80%A2+GitHub+Actions+%E2%80%A2+Linux;Shipping+Containers+%26+Production+RAG+Pipelines" alt="Shweta Jaiswal — Cloud & Infrastructure Engineer" />
</a>

<br/>

![Open to Work](https://img.shields.io/badge/OPEN_TO_WORK-CLOUD_%7C_DEVOPS_%7C_AI_INFRA-a855f7?style=for-the-badge&labelColor=0b0614)
![Location](https://img.shields.io/badge/BASE-INDIA-38bdf8?style=for-the-badge&labelColor=0b0614)

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-0b0614?style=for-the-badge&logo=vercel&logoColor=c084fc)](https://shweta-jaiswal.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0b0614?style=for-the-badge&logo=linkedin&logoColor=38bdf8)](https://www.linkedin.com/in/shwetajaiswal2004/)
[![LeetCode](https://img.shields.io/badge/LeetCode_400%2B-0b0614?style=for-the-badge&logo=leetcode&logoColor=a855f7)](https://leetcode.com/u/jaiswalshweta)
[![Email](https://img.shields.io/badge/Email-0b0614?style=for-the-badge&logo=gmail&logoColor=e879f9)](mailto:jaiswalshweta021@gmail.com)

</div>

---

```yaml
# shweta@aws-cloud:~$ cat profile.yaml
engineer: Shweta Jaiswal
education: B.Tech, Computer Science & Engineering (2022–2026) · Lovely Professional University
focus:
  - AWS Infrastructure & Networking (EC2, VPC, IAM, S3, ECR, EBS)
  - Infrastructure as Code (Terraform modules & automated validation)
  - Containers & CI/CD (Docker, Compose, GitHub Actions, self-hosted runners)
  - Cloud-Ready Backend & AI Systems (Spring Boot, FastAPI, Hybrid RAG)
currently_building:
  - Kubernetes / EKS workloads & GitOps workflows
  - AWS Solutions Architect – Associate (SAA-C03) prep
  - Production hardening (HTTPS/ALB, Secrets Manager, observability)
availability: Open to entry-level Cloud, DevOps & AI Infra roles across India
```

> I turn backend and AI applications into **reproducible, containerized systems**—wiring together AWS compute, IAM, Docker, CI/CD pipelines, and Terraform from code to deployment.

---

## Architecture Snapshot

A high-level view of the cloud delivery and infrastructure patterns across my repositories:

```text
  [1] Containerized Service Delivery (Deployed on AWS)
  ────────────────────────────────────────────────────────────────────
  git push main
       │
       ▼
  GitHub Actions (CI) ──► Build & Test (Maven / Pytest)
       │
       ▼
  Amazon ECR ───────────► Multi-stage, non-root Docker images
       │
       ▼
  AWS EC2 (Ubuntu) ─────► Self-hosted runner · IAM role (no static keys)
       │                  Docker Compose · /api/v1/health deploy gate
       ├──► Spring Boot Payment Service  (PostgreSQL · Redis · RabbitMQ)
       └──► FastAPI Hybrid RAG Platform  (PostgreSQL + pgvector · SSE)


  [2] Infrastructure as Code Workflow (Validated in CI)
  ────────────────────────────────────────────────────────────────────
  Terraform (modules/vpc) ──► Pull Request
       │
       ▼
  GitHub Actions ───────────► terraform fmt -check -recursive
                              terraform init -backend=false
                              terraform validate
  Scope: VPC · IGW · Public/Private Subnets · Route Tables · Web SG
```

---

## Featured Systems

### 01 · [Payment Service — CI/CD & AWS Deployment](https://github.com/2004shweta/payment-service-production)
`Java 17` `Spring Boot` `PostgreSQL` `Redis` `RabbitMQ` `Docker` `GitHub Actions` `AWS ECR` `AWS EC2` `IAM`

- Automated **CI/CD pipeline** with a **self-hosted GitHub Actions runner on EC2**, pulling images from **Amazon ECR** and deploying via `docker-compose.aws.yml`.
- **Hardened container runtime:** multi-stage Dockerfile with a non-root user (`USER spring:spring`) and a post-deploy health gate (`GET /api/v1/health`).
- Keyless **AWS IAM instance role** authentication on EC2, idempotent REST APIs, Redis caching, RabbitMQ async messaging, and Testcontainers integration tests.

---

### 02 · [Enterprise AI Knowledge Platform — Hybrid RAG](https://github.com/2004shweta/enterprise-ai-knowledge-platform)
`Python` `FastAPI` `LangGraph` `LangChain` `PostgreSQL` `pgvector` `Docker` `AWS EC2` `S3` `Lambda` `GitHub Actions`

- **Hybrid retrieval pipeline** combining **BM25 keyword search** + **dense vector search (`pgvector`)** with result fusion and **cross-encoder reranking** before LLM generation.
- Production backend features: **JWT auth & access control**, **SSE streaming**, rate limiting, query caching, conversation history, **Alembic** migrations, and **Langfuse** tracing.
- Containerized FastAPI + `pgvector` stack deployed on **AWS EC2**, with an S3 ingestion trigger (`lambda/s3_ingest_trigger.py`) and **GitHub Actions CI**.

---

### 03 · [AWS Terraform Infrastructure — Modular VPC](https://github.com/2004shweta/aws-terraform-infrastructure)
`Terraform` `HCL` `AWS VPC` `Subnets` `Route Tables` `Security Groups` `GitHub Actions`

- Reusable `modules/vpc` module modeling a segmented AWS network: **VPC, Internet Gateway, public/private subnets, route tables, and a web security group** (no SSH exposed).
- Automated **GitHub Actions validation pipeline** running `terraform fmt -check -recursive`, `init -backend=false`, and `validate` on every pull request and push.
- *Status: IaC design & CI validation exercise (not provisioned to live AWS yet).*

---

### 04 · [Cloud Engineering Portfolio](https://github.com/2004shweta/my-portfolio) · [Live Site ↗](https://shweta-jaiswal.vercel.app/)
`React` `Vite` `JavaScript` `CSS`

- Responsive personal portfolio showcasing cloud projects, technical skills, credentials, and engineering progress.

---

## Tech Stack

<div align="center">

| Domain | Stack |
| :--- | :--- |
| **Cloud (AWS)** | ![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white) ![EC2](https://img.shields.io/badge/EC2-161024?style=flat-square) ![VPC](https://img.shields.io/badge/VPC-161024?style=flat-square) ![IAM](https://img.shields.io/badge/IAM-161024?style=flat-square) ![S3](https://img.shields.io/badge/S3-161024?style=flat-square) ![ECR](https://img.shields.io/badge/ECR-161024?style=flat-square) ![EBS](https://img.shields.io/badge/EBS-161024?style=flat-square) |
| **IaC & CI/CD** | ![Terraform](https://img.shields.io/badge/Terraform-161024?style=flat-square&logo=terraform&logoColor=844FBA) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-161024?style=flat-square&logo=githubactions&logoColor=2088FF) ![Git](https://img.shields.io/badge/Git-161024?style=flat-square&logo=git&logoColor=F05032) |
| **Containers & OS** | ![Docker](https://img.shields.io/badge/Docker-161024?style=flat-square&logo=docker&logoColor=2496ED) ![Compose](https://img.shields.io/badge/Docker_Compose-161024?style=flat-square&logo=docker&logoColor=38bdf8) ![Ubuntu](https://img.shields.io/badge/Ubuntu_Linux-161024?style=flat-square&logo=ubuntu&logoColor=E95420) ![Bash](https://img.shields.io/badge/Bash-161024?style=flat-square&logo=gnubash&logoColor=4EAA25) |
| **Backend & Languages** | ![Java](https://img.shields.io/badge/Java_17-161024?style=flat-square&logo=openjdk&logoColor=EA2D2E) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-161024?style=flat-square&logo=springboot&logoColor=6DB33F) ![Python](https://img.shields.io/badge/Python-161024?style=flat-square&logo=python&logoColor=3776AB) ![FastAPI](https://img.shields.io/badge/FastAPI-161024?style=flat-square&logo=fastapi&logoColor=009688) ![JavaScript](https://img.shields.io/badge/JavaScript-161024?style=flat-square&logo=javascript&logoColor=F7DF1E) ![SQL](https://img.shields.io/badge/SQL-161024?style=flat-square) |
| **Data, Messaging & AI** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-161024?style=flat-square&logo=postgresql&logoColor=4169E1) ![pgvector](https://img.shields.io/badge/pgvector-161024?style=flat-square) ![Redis](https://img.shields.io/badge/Redis-161024?style=flat-square&logo=redis&logoColor=DC382D) ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-161024?style=flat-square&logo=rabbitmq&logoColor=FF6600) ![LangGraph](https://img.shields.io/badge/LangGraph_%2F_LangChain-161024?style=flat-square&logo=langchain&logoColor=c084fc) |
| **Exploring Next** | ![Kubernetes](https://img.shields.io/badge/Kubernetes-161024?style=flat-square&logo=kubernetes&logoColor=326CE5) ![EKS](https://img.shields.io/badge/AWS_EKS-161024?style=flat-square) ![GitOps](https://img.shields.io/badge/GitOps-161024?style=flat-square) ![MLOps](https://img.shields.io/badge/MLOps-161024?style=flat-square) |

</div>

---

## Credentials & Track Record

```bash
$ ls -la ./credentials
[IN_PROGRESS]  aws-solutions-architect-associate   # SAA-C03 certification prep
[COMPLETED]    nptel-cloud-computing-concepts      # Cloud fundamentals
[COMPLETED]    postman-api-student-expert          # REST API workflows
[TOP_1%]       gssoc-2024                          # GirlScript Summer of Code (28,000+ participants)
[400+_SOLVED]  leetcode-dsa                        # Consistent problem-solving
```

---

## Engineering Roadmap

```text
[ ] Remote Terraform state (S3 + locking) & live VPC provisioning
[ ] Kubernetes & AWS EKS deployments for containerized microservices
[ ] Production hardening: HTTPS/ALB, AWS Secrets Manager & centralized logs
[ ] Observability (Prometheus + Grafana) & RAG evaluation metrics (Recall@K / MRR)
```

---

<div align="center">

**Let's connect on Cloud, DevOps, Infrastructure, and AI Systems.**

[![LinkedIn](https://img.shields.io/badge/CONNECT_ON_LINKEDIN-0b0614?style=for-the-badge&logo=linkedin&logoColor=38bdf8)](https://www.linkedin.com/in/shwetajaiswal2004/)
[![Email](https://img.shields.io/badge/SEND_AN_EMAIL-0b0614?style=for-the-badge&logo=gmail&logoColor=e879f9)](mailto:jaiswalshweta021@gmail.com)
[![Portfolio](https://img.shields.io/badge/VIEW_PORTFOLIO-0b0614?style=for-the-badge&logo=vercel&logoColor=c084fc)](https://shweta-jaiswal.vercel.app/)

`echo "Automate everything. Verify with health checks. Keep shipping."`

</div>
