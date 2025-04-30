# 🚀 Mindjunkies CI/CD Pipeline Documentation

## 📌 Overview

The **Mindjunkies** platform uses a fully automated **CI/CD pipeline** powered by **GitHub Actions**, integrated with **Docker** and deployed onto a **DigitalOcean Kubernetes cluster**.  
This ensures rapid, secure, and consistent delivery of features — from code commit to production rollout — with minimal manual intervention.

---

## 🛠️ CI/CD Workflow

### 🔁 1. Continuous Integration (CI)
Every `push` or `pull request` to the deployment branches triggers the CI workflow:

- ✅ **Run unit and integration tests**
- 🔍 **Lint and format checks** (e.g., `ruff`, `black`)
- 🧪 **Static analysis** and vulnerability scanning
- 🐳 **Build Docker image**
- 🔐 **Inject secrets securely via GitHub Secrets**

### 🚀 2. Continuous Deployment (CD)
After a successful CI:

- 📦 **Docker image is pushed** to DigitalOcean Container Registry
- ⚙️ **Kubernetes deployment YAMLs are applied**
- 🔁 **Rolling updates** ensure zero-downtime deployments
- 🩺 **Health probes** confirm app readiness

---

## 🧰 Tools & Technologies

| Tool/Service          | Description                                |
|-----------------------|--------------------------------------------|
| **GitHub Actions**     | Automates CI/CD workflows                  |
| **Docker**             | Builds reproducible containers             |
| **Kubernetes (DO)**    | Orchestrates deployments, scaling & health |
| **kubectl**            | CLI to manage Kubernetes resources         |
| **Helm (optional)**    | Manages application packages on K8s        |
| **PostgreSQL, Redis, Elasticsearch** | Core backing services |
| **GitHub Secrets**     | Manages encrypted credentials              |

---

## ⚙️ Deployment Pipeline Breakdown

```
Developer pushes to GitHub →
  GitHub Actions triggers CI/CD →
    ✅ Tests pass →
    🐳 Docker image built and pushed →
    🧠 Kubernetes deployment triggered →
    🌐 Redis, Elasticsearch auto-integrated →
```

---

## 🔐 Security Best Practices

- 🔒 All credentials (DB, API keys, SMTP) stored in **GitHub Secrets**
- ✅ Kubernetes secrets injected automatically at runtime
- 🔁 Secrets are **never hardcoded** in the repo
- 🔐 Role-Based Access Control (RBAC) in Kubernetes limits access
- 🛡 CI runners are ephemeral and scoped to least privilege

---

## 🔄 Rollback & Observability

- 🧪 Post-deployment tests verify application status
- ⏮ Rollbacks supported via `kubectl rollout undo deployment/<name>`
- 🔁 Zero-downtime guaranteed by K8s **rolling deployments**

---

## 📈 Key Benefits

| Benefit                      | Description                                    |
|-----------------------------|------------------------------------------------|
| ⚡ Rapid Delivery            | Features ship in minutes                      |
| 🤖 Automation Everywhere     | Manual deployment steps fully removed         |
| ✅ Consistent Environments   | Same image across all stages (dev, staging, prod) |
| 💥 Rollback Support          | Automatic and manual rollbacks supported      |
| 🔄 Scalable Architecture     | Auto-scale via Kubernetes when load increases |

---

## 📄 GitHub Actions Workflow

- 📦 Goto [`📁 .github/workflows/`](./.github/workflows/) to view the full GitHub Actions workflows  
- ☸️ Goto [`📁 k8s/`](./k8s/) to view the full Kubernetes deployment configs


- 🔧 View [`build.yml`](./.github/workflows/build.yml)
- ☸️ View [`deployment.yaml`](./k8s/deployment.yaml)

