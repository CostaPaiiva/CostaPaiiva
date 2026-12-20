# Thiago Paiva

**Data Engineer • Security-by-Design • Cloud & Lakehouse Architectures**

Data Engineer focused on designing batch, streaming, and cloud lakehouse architectures where security, data contracts, and reliability are engineered from day one. My work bridges production-minded data pipelines with least-privilege IAM, infrastructure hardening, and automated DevSecOps.

## Core Engineering Principles

- **Security-by-Design:** Enforce least-privilege IAM/RBAC, short-lived STS credentials (`AssumeRole` with `ExternalId`), Secrets Manager, KMS encryption (SSE-KMS), append-only object storage policies, and hardened non-root containers (`read_only`, `cap_drop: ALL`).
- **Data Reliability & Governance:** Protect analytical layers with strict Pydantic data contracts (`extra="forbid"`), deterministic SHA-256 idempotency, isolated DLQ/quarantine zones, dimensional dbt modeling, Great Expectations checks, and documented ADRs.
- **Automated DevSecOps:** Shift security and quality left through CI pipelines running Ruff, Mypy, Pytest, Bandit (SAST), Checkov (IaC SAST), Gitleaks, pip-audit, and Trivy container/IaC scanning, plus SQL-based SIEM detection engineering under read-only roles.

## Featured Architectures

| Project | Focus | Key Controls & Stack |
| --- | --- | --- |
| [cloud-datalake-sentinel](https://github.com/CostaPaiiva/Software-Projects-Portfolio/tree/main/cloud-datalake-sentinel) | AWS Data Lakehouse & SQL SIEM Detection | Terraform (KMS CMK, S3 SSE-KMS, TLS), STS + Secrets Manager, Pydantic, non-root Docker, Trivy, CloudTrail simulator, read-only SIEM role |
| [crypto-stream-lakehouse](https://github.com/CostaPaiiva/Portfolio-Showcase/tree/main/crypto-stream-lakehouse) | Real-Time Streaming Lakehouse & Defense in Depth | Redpanda, MinIO Parquet (append-only IAM), PostgreSQL 16 (RBAC), Pydantic + DLQ, hardened Docker, GitHub Actions (Bandit, Gitleaks, Trivy) |
| [urbanflow-aws-lakehouse](https://github.com/CostaPaiiva/Portfolio-Showcase/tree/main/urbanflow-aws-lakehouse) *(In Progress)* | AWS Medallion Lakehouse (LocalStack) & IaC Security | Terraform (KMS CMK, S3 Bucket Keys, Kinesis, SQS DLQ), IAM `sts:ExternalId`, Checkov SAST, Pydantic v2, non-root Docker |
| [CineLake-AI](https://github.com/CostaPaiiva/Portfolio-Showcase/tree/main/CineLake-AI) | End-to-End Data Platform, Streaming & RAG/MCP | Kafka + DLQ, MinIO Parquet, PostgreSQL `pgvector`, dbt, Great Expectations, MLflow, FastAPI, Redis, Terraform, CI/CD (Mypy, Trivy) |

**Portfolio Hubs:** [Portfolio-Showcase](https://github.com/CostaPaiiva/Portfolio-Showcase) · [Data-Engineering-Portfolio](https://github.com/CostaPaiiva/Data-Engineering-Portfolio) · [Data-Science-Portfolio](https://github.com/CostaPaiiva/Data-Science-Portfolio) · [Software-Projects-Portfolio](https://github.com/CostaPaiiva/Software-Projects-Portfolio)

## Technical Stack

- **Data & Streaming:** Python, SQL, Apache Kafka, Redpanda, AWS Kinesis, WebSockets, PySpark, Apache Airflow, dbt, Great Expectations, SQLFluff, Pydantic, Apache Parquet, PostgreSQL (`pgvector`), Pandas, SQLAlchemy, Alembic
- **Cloud & Platform:** AWS (S3, KMS, IAM/STS, Kinesis, SQS, Secrets Manager, CloudWatch), LocalStack, MinIO, Terraform, Docker, Docker Compose, Redis, FastAPI, Prometheus, Grafana, Apache Superset, Power BI, Streamlit, Nginx/TLS
- **Security & DevSecOps:** IAM & RBAC Least Privilege, KMS CMK / SSE-KMS, Container Hardening (non-root, `read_only`, `cap_drop`), SQL SIEM Detection Engineering, GitHub Actions, Ruff, Mypy, Pytest, Bandit, Checkov, Gitleaks, pip-audit, Trivy

## Academic Background

- **B.S. in Information Systems**
- **4x Postgraduate Degrees:** Information Security · Data Science · Artificial Intelligence · Software Engineering

## Connect

- **LinkedIn:** [linkedin.com/in/thiagopaiiva](https://www.linkedin.com/in/thiagopaiiva/)
