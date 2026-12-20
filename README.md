# DevOps Portfolio

Welcome to my DevOps portfolio.

This repository documents my transition from **Embedded Systems Engineering** to **Cloud & DevOps Engineering** through hands-on, production-inspired projects.

Rather than simply following tutorials, I focus on understanding the underlying concepts, making architectural decisions, and documenting the implementation, challenges, and lessons learned from each project.

## Projects

| # | Project | Status | Technologies |
|---|---------|--------|--------------|
| 01 | [AWS Containerized CI/CD Pipeline](projects/01-aws-containerized-cicd-pipeline/README.md) | Completed | GitHub Actions, Docker, Amazon ECR, Elastic Beanstalk, IAM |
| 02 | [SitePulse: Website Health Monitoring Platform](projects/02-sitepulse/README.md) | Flagship project | AWS (EC2, RDS, ECR, IAM, SSM, CloudWatch), Terraform, Docker, GitHub Actions, Kubernetes, Helm, Argo CD, Prometheus, Grafana, Alertmanager |

### Project 02: SitePulse

SitePulse is a full-stack TypeScript application that monitors website availability and response time. I built it to work through the whole DevOps lifecycle on one real codebase:

* **Application:** React and Vite frontend, Express API, a background scan worker with SSRF-safe scanning, and PostgreSQL.
* **AWS deployment:** Terraform-provisioned VPC, EC2 and RDS, with GitHub Actions publishing images to Amazon ECR and deploying through AWS Systems Manager. Authentication uses GitHub OIDC, with no stored AWS keys. This environment was shut down after verification to avoid ongoing cost. The Terraform and runbooks are kept for recreation.
* **Kubernetes deployment:** a local Kind cluster using Helm charts, with Argo CD (GitOps) managing the application and the observability stack under separate, restricted projects.
* **Observability:** application metrics scraped by Prometheus, kube-state-metrics, a Git-provisioned Grafana dashboard, and Alertmanager routing alerts to Slack. This runs on the local cluster only.

The two deployment paths are separate and are documented that way.

* [SitePulse documentation](projects/02-sitepulse/README.md)
* [SitePulse source repository](https://github.com/ananthu-sunil/sitepulse)

> More projects will be added as I continue building and learning.

---

## Repository Structure

```text
devops-portfolio/
├── README.md
└── projects/
    ├── 01-aws-containerized-cicd-pipeline/
    │   ├── README.md
    │   └── images/
    └── 02-sitepulse/
        ├── README.md                    Overview, stack, deployment paths, verification status
        ├── ARCHITECTURE.md              Application, AWS, CI/CD, Kubernetes, observability diagrams
        ├── IMPLEMENTATION.md            Monorepo, API, worker, Docker, Compose, migrations
        ├── AWS-DEPLOYMENT.md            Terraform, network, IAM, OIDC, SSM, deployment, lifecycle
        ├── KUBERNETES-GITOPS.md         Kind, Helm, Argo CD, sync behavior, precautions
        ├── OBSERVABILITY.md             Metrics, Prometheus, Grafana, Alertmanager, Slack
        ├── ENGINEERING-DECISIONS.md     Thirteen decisions and their trade-offs
        ├── CHALLENGES-AND-LEARNINGS.md  Problems, root causes, fixes, known limitations
        └── images/
```

Project 01 includes:

* Objective
* Architecture
* Technologies Used
* Implementation
* Challenges
* Key Learnings
* Future Improvements

Project 02 is documented across the eight files above, because of its scope. The overview in its README links to each one.

---

## Goals

* Build production-inspired Cloud & DevOps projects
* Gain practical experience with AWS and modern DevOps tools
* Document engineering decisions and lessons learned
* Create a portfolio that demonstrates hands-on problem-solving

---
Thank you for visiting my portfolio.

"I believe the best way to learn Cloud & DevOps is by building real projects, understanding the trade-offs behind technical decisions, and continuously improving them."
