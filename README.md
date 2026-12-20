# Pranav Bansal

> **I build and operate the platform layer behind Agentic AI products.**
> _Senior AI Platform Engineer @ Wyzard.ai | Kubernetes · Cloud Migrations · FinOps_

Gurugram, India | [Portfolio Website](https://okpranavbansal.github.io) | [LinkedIn](https://www.linkedin.com/in/okpranavbansal/) | [Email](mailto:okpranavbansal@gmail.com) | [X](https://x.com/okpranavbansal)

I run GKE, GitOps and cloud cost work for AI products, including LLM observability with Datadog and Langfuse.

---

### 🎯 Focus for 2026

- **Depth:** Python and Kubernetes internals.
- **AI infrastructure:** Deployment patterns for open-weights models (vLLM, serverless GPUs).
- **Cost & FinOps:** Cut monthly GCP spend by ~44% (compute right-sizing, idle compute cleanup, AI workload tuning and GCS/container-image/AI governance policies). Cut monthly messaging spend by ~88% (Confluent to GCP MSAK, 2026) and AWS infrastructure spend by 50–60% with Spot and RDS tuning in 2025. That AWS number is not the GCP migration.
- **Digital Garden & Social Brand:** Sharing learnings in SRE, FinOps and Charlie Munger's mental models across LinkedIn and X/Twitter.

---

### 🚀 High-Impact Migrations & Proof of Work

My best work involves zero-downtime cutovers and significant architectural shifts:

- **[`aws-to-gcp-migration-playbook`](https://github.com/okpranavbansal/aws-to-gcp-migration-playbook)** — AWS ECS Fargate to GKE migration playbook, Workload Identity mapping and Gateway API rollout.
- **Messaging cutover (Confluent to GCP MSAK)** — Cut ~88% of monthly messaging spend with a drain-and-repoint cutover inside a 4-hour window. No lost messages and no application code changes.
- **MongoDB cutover (Atlas to GKE self-managed)** — Cut database licensing costs and established full governance by migrating from MongoDB Atlas to a self-managed replica set on GKE via the MongoDB Community Kubernetes Operator and `mongot` search.
- **[`k8s-cost-optimizer`](https://github.com/okpranavbansal/k8s-cost-optimizer)** — Terraform modules and Bash scripts for AWS ECS Fargate Spot (50/50) orchestration alongside ECR lifecycle, CloudWatch retention, task right-sizing and unused EIP/ALB cleanup.
- **[`gke-observability-stack`](https://github.com/okpranavbansal/gke-observability-stack)** — Reference GKE observability stack (Prometheus, Grafana, Loki, Tempo with Workload Identity and Kustomize). In production: supported ASTRA (OLX Indonesia, 80+ microservices serving 9M+ MAU) migrating from New Relic to Datadog/Loki, and operated Wyzard telemetry on Datadog and Langfuse.
- **[`sre-runbooks`](https://github.com/okpranavbansal/sre-runbooks)** — Production incident runbooks, SLO alert policies and on-call cutover checklists for Kubernetes, Cloud DNS and Kafka.
- **[`llm-infra-on-bedrock`](https://github.com/okpranavbansal/llm-infra-on-bedrock)** — AWS-era Terraform and Kubernetes reference patterns for LLM microservices running on AWS Bedrock, ECS Fargate and Kafka.
- **[`kafka-realtime-analytics`](https://github.com/okpranavbansal/kafka-realtime-analytics)** — Real-time analytics platform built with Apache Kafka, Apache Pinot and Apache Superset (Hackathon 2025 Runner-Up).
- **Serverless GPU inference (Gemma 4 on Cloud Run)** — Open-weights Gemma 4 deployment pattern on Cloud Run with NVIDIA L4 GPUs, Run:ai GCS streaming and vLLM FP8 quantization.
- **[`gram-text-editor`](https://github.com/okpranavbansal/gram-text-editor)** — Built a Vim-style terminal text editor from scratch in C (POSIX `termios`, raw escape-sequence terminal I/O and incremental search).

---

### 🛠️ Core Stack

_The tools I use in production right now._

![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat&logo=googlecloud&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Cloud Run](https://img.shields.io/badge/Cloud%20Run-4285F4?style=flat&logo=googlecloud&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat&logo=apachekafka&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat&logo=argo&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)
![Datadog](https://img.shields.io/badge/Datadog-632CA6?style=flat&logo=datadog&logoColor=white)
![Langfuse](https://img.shields.io/badge/Langfuse-000000?style=flat&logo=langfuse&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)

---

### 📈 GitHub Activity

<p align="center">
  <img src="https://github-stats-extended.vercel.app/api?username=okpranavbansal&show_icons=true&theme=transparent&hide_border=true" alt="Pranav's GitHub Stats" />
  <img src="https://github-stats-extended.vercel.app/api/top-langs/?username=okpranavbansal&layout=compact&theme=transparent&hide_border=true" alt="Pranav's Top Languages" />
</p>

---

### 🏍️ Beyond the Terminal

When I'm not writing Terraform or debugging Kubernetes, I'm:

- Riding my **Royal Enfield Electra**.
- Applying **Charlie Munger's mental models** to system design, personal finance and investing.
- Playing Chess (catch me on [Chess.com](https://www.chess.com/member/okpranavbansal)).
