# Hi, I'm Teja Reddy 👋

Cloud infrastructure engineer at **PwC, Hyderabad**, working on Kubernetes, Red Hat OpenShift, CI/CD and AWS.
I'm interested in **reliable distributed systems**: how failures spread across services, and how platforms can detect and recover from them safely.

## What I work on

- Running and upgrading **OpenShift / Kubernetes** clusters for enterprise workloads
- Building **Jenkins, GitLab CI and GitHub Actions** pipelines
- **GitOps** with Argo CD, and **infrastructure as code** with Terraform in my personal projects
- **Observability** with Prometheus, Grafana, Loki and OpenTelemetry

## Featured projects

### [SecureCloud: Cloud-Native DevSecOps and GitOps Platform](https://github.com/teja-reddy43/securecloud-devsecops)
A FastAPI service delivered end to end through a secure pipeline:
- GitHub Actions CI with tests and security scanning (Gitleaks, Semgrep, Trivy, Checkov), images published to GHCR
- Kubernetes deployment with health probes, resource limits and hardened security settings, synced by Argo CD
- AWS networking provisioned with Terraform
- Metrics, alerts, dashboards, logs and traces with Prometheus, Grafana, Loki, Grafana Alloy, OpenTelemetry and Tempo

### [AI-Ops-Agent: Kubernetes Diagnosis with Guarded Auto-Remediation](https://github.com/teja-reddy43/AI-Ops-Agent)
A Python CLI that finds unhealthy pods, diagnoses them with deterministic rules first and Claude second, and only applies allowlisted fixes:
- Rules for OOMKilled, ImagePullBackOff, missing Secrets/ConfigMaps, unschedulable pods and dependency crash loops
- Dry run by default, action allowlist, protected namespaces, bounded scaling, least-privilege RBAC
- Tested with pytest, packaged as a hardened container and CronJob, image built and Trivy-scanned in CI

### [terraform-aws-eks-platform: Modular EKS with Terraform](https://github.com/teja-reddy43/terraform-aws-eks-platform)
Reusable Terraform modules for a multi-AZ VPC and a hardened Amazon EKS cluster:
- VPC built from scratch: public/private subnets, NAT, per-AZ routing, flow logs
- EKS with KMS-encrypted secrets, control plane audit logs, IRSA, private nodes with SSM access
- CI with terraform fmt, validate, TFLint and Checkov on every pull request

## Tech stack

**Cloud:** AWS (EC2, S3, EKS, IAM, CloudWatch), Azure, IBM Cloud
**Containers:** Docker, Kubernetes, Red Hat OpenShift, Helm
**CI/CD and IaC:** Jenkins, GitLab CI, GitHub Actions, Argo CD, Terraform
**Security:** Trivy, Semgrep, Gitleaks, Checkov
**Observability:** Prometheus, Grafana, Loki, OpenTelemetry, Tempo
**AI:** Claude API (Anthropic), LLM-assisted operations
**Languages:** Python, Bash, JavaScript, SQL

## Certifications

AWS Certified Solutions Architect – Associate · Microsoft Azure Fundamentals (AZ-900) · OCI 2025 AI Foundations Associate

## Learning repos

Some repositories here are forks I used to learn Docker, Jenkins, Terraform and Python for DevOps. My own work is pinned above.

📫 peesariteja71@gmail.com
