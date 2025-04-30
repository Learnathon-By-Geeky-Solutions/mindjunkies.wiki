# 🚀 Deployment & Production

The Mindjunkies platform is deployed to a scalable **Kubernetes cluster** on **DigitalOcean** using a GitHub Actions-powered CI/CD pipeline. It ensures seamless, secure, and automated delivery of new code to production.

## 🗂 Directory Structure

- 🐙 CI/CD workflows: [`📁 .github/workflows/`](./.github/workflows/)
- ☸️ Kubernetes configs: [`📁 k8s/`](./k8s/)
- 🔐 Production secrets: Managed securely via GitHub Secrets and Kubernetes secrets

## 🌐 Infrastructure Highlights

| Component              | Technology                     |
|------------------------|---------------------------------|
| Application Platform   | Django                         |
| Containerization       | Docker                         |
| Orchestration          | Kubernetes (DigitalOcean)      |
| Ingress (TODO)         | NGINX + Cert-Manager (HTTPS)   |
| Database               | PostgreSQL (DigitalOcean DBaaS)|
| Caching                | Redis                          |
| Search Indexing        | Elasticsearch                  |
| Object Storage         | DigitalOcean Spaces (S3)       |
| Email Service          | Postmark (API + SMTP fallback) |

## 🔐 HTTPS & Domain

- 🌐 Production domain: `http://biddyapeeth.mindjunkies.tech`
- 🔒 TLS/SSL: Auto-managed with Let's Encrypt via `cert-manager` (TODO)
- ✅ Health checks: K8s readiness/liveness probes ensure uptime

## 🧩 Deployment Workflow

1. Developer pushes to `main` or `deployment-digitalocean`
2. GitHub Actions:
   - Runs tests
   - Builds Docker image
   - Pushes to DO Container Registry
   - Applies updated YAMLs via `kubectl`
3. Kubernetes performs rolling update
4. CI triggers post-deploy Jobs:
   - `migrate.sh` (DB migrations)
   - `collectstatic.sh` (Django static files)

## ⏮ Rollback Support

- Manual rollback:
  ```bash
  kubectl rollout undo deployment/django-mindjunkies-web-deployment
  ```

---

With this setup, we guarantee secure, repeatable, and zero-downtime deployments to production.