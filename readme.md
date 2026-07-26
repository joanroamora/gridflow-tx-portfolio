# GridFlow-TX: Cloud Infrastructure, Automation, and Observability Platform

## Overview
GridFlow-TX-Feature3 is a comprehensive DevOps and analytics engineering solution designed to manage, analyze, and deploy energy intelligence services for the Texas grid (ERCOT). This project bridges advanced data analytics with robust, production-grade cloud infrastructure and real-time monitoring.

---

## 🛠️ Tech Stack
* **Cloud & IaC:** AWS (VPC, EC2, S3), Terraform
* **Automation:** Ansible, Docker, Docker Compose
* **Backend & Analytics:** Python, Flask/FastAPI services, BESS & ERCOT modules
* **Observability:** Prometheus, Grafana, Loki, Promtail, Tempo
* **CI/CD:** GitHub Actions

---

## 🏗️ Key Technical Components

### 1. Infrastructure as Code (IaC)
* **Modular Terraform Setup:** Configured dedicated modules for VPC, EC2, and S3, ensuring a reproducible, secure, and scalable cloud architecture on AWS.

### 2. Configuration Management & Automation
* **Ansible Playbooks:** Automated node setup (`setup-node.yml`) and application deployment (`deploy-app.yml`) using structured inventory management.

### 3. Microservices & Energy Analytics
* **Python Services:** Built scalable modules (`bess_intelligence.py`, `live_analytics.py`, `service_registry.py`) focusing on BESS (Battery Energy Storage Systems) and ERCOT-specific testing logic.

### 4. Advanced Observability Stack
* **Full Monitoring Suite:** Integrated Prometheus, Grafana (featuring custom dashboards for microservice performance and OS health), Loki, Promtail, Tempo, and custom telemetry tracing.

### 5. CI/CD & Containerization
* **Automation:** Containerized workflows via Docker and Docker Compose, supported by automated GitHub Actions pipelines (`ci.yml` and `cd.yml`).

---

## 🧪 Testing & Quality Assurance
* **Automated Tests:** Includes a robust test suite using `pytest` (`test_bess_intelligence.py`, `test_dashboard.py`, `test_observability.py`) to ensure service reliability and code quality before deployment.

---

## 🚀 Quick Start (Local Deployment)

To run the application and monitoring stack locally using Docker Compose:

```bash
# Clone the repository
git clone [https://github.com/joanroamora/GridFlow-TX-Feature3.git](https://github.com/joanroamora/GridFlow-TX-Feature3.git)
cd GridFlow-TX-Feature3

# Start services with Docker Compose
docker-compose up --build
