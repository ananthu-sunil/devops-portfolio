# Project 02 - SitePulse: Website Health Monitoring Platform

> Flagship project. Source code: [ananthu-sunil/sitepulse](https://github.com/ananthu-sunil/sitepulse)
>
> This documentation reflects the SitePulse repository at commit
> [`ca5ce69`](https://github.com/ananthu-sunil/sitepulse/commit/ca5ce69) (20 December 2026).

## Introduction

SitePulse is a full-stack application that monitors website availability and response time. A user registers a URL. A background worker requests it on a fixed interval, stores each result in PostgreSQL, and the dashboard and API report status, 24-hour uptime, average response time and consecutive failures.

I built it as a vehicle for the complete DevOps lifecycle rather than as an application product. The application is deliberately small and clean, so the engineering effort could go into what surrounds it: containerization, automated validation, cloud infrastructure as code, secret handling, deployment automation, Kubernetes, GitOps and observability.

Coming from embedded software, the part I care most about is operational correctness. A system is not finished when the code compiles. It has to start in the right order, fail visibly, expose its own health, and be rebuildable from Git. Most design decisions in this project follow from that.

## Two deployment paths

SitePulse has two deployment paths. They share the same application and Dockerfiles, and they are **not** one system.

| | AWS deployment | Kubernetes deployment |
|---|---|---|
| Purpose | Production-style hosting on AWS | Learning and validating Kubernetes, Helm and GitOps |
| Where it runs | One EC2 instance and Amazon RDS in a Terraform-managed VPC | A single-node [Kind](https://kind.sigs.k8s.io/) cluster on my workstation |
| Packaging | Docker Compose (`compose.prod.yml`) | Helm charts |
| Delivery | GitHub Actions, then SSM Run Command | Argo CD syncing from Git |
| Database | Amazon RDS for PostgreSQL 17 | PostgreSQL 17 Pod with a PersistentVolumeClaim |
| Metrics and alerting | CloudWatch logs, alarms and dashboard | Prometheus, kube-state-metrics, Grafana, Alertmanager, Slack |
| Current state | Shut down to avoid cost (see [Project status](#project-status)) | Local, started on demand |

**Argo CD does not manage the AWS deployment.** The Prometheus and Grafana stack is not deployed on AWS. Both points are easy to get wrong when describing the project, so every document keeps the two paths apart.

## Project highlights

Everything below exists in the repository. The [status table](#verification-status) says how each item was verified.

- **Full-stack TypeScript monorepo.** React 19 and Vite frontend, Express 5 API, background scan worker and a shared backend package, as npm workspaces.
- **Containerized.** Multi-stage Dockerfiles for server, worker and client (Nginx). The server and worker run as a non-root user. Docker Compose runs the whole stack, with migrations as an explicit step.
- **SSRF-aware scanning.** The worker resolves each hostname, rejects private, loopback, link-local and other non-public addresses, pins the connection to the validated address, and re-validates redirects.
- **CI quality gates.** Pull requests run type checks, tests against a real PostgreSQL 17 service, image builds, Nginx and Content-Security-Policy checks, Helm lint and render, schema validation of Kubernetes and Argo CD manifests, `promtool` and `amtool` checks, and offline Terraform validation and tests.
- **Terraform on AWS.** VPC with one public and two private subnets, EC2 host, private RDS PostgreSQL, security groups, IAM, CloudWatch logs, alarms and dashboard. State lives in a versioned, encrypted S3 bucket created by a separate bootstrap root.
- **Keyless CI/CD.** GitHub Actions authenticates to AWS with OIDC. One role pushes images to Amazon ECR. A second, narrower role can only send one approved SSM command to one instance.
- **Secret handling on the host.** The database URL is an SSM Parameter Store SecureString. It is written to a tmpfs file and mounted into containers as a file, never as an environment variable.
- **Kubernetes with Helm.** Two charts: the application (`infra/helm/sitepulse`) and the observability stack (`infra/helm/observability`).
- **GitOps with Argo CD.** Two Applications and two AppProjects, with automated sync, self-healing and pruning. The database volume is protected from pruning.
- **Prometheus metrics.** Application metrics from the API and worker, plus Kubernetes object state from kube-state-metrics.
- **Grafana dashboard in Git.** Datasource and dashboard are provisioned from files, not built in the UI.
- **Alerting.** Ten Prometheus alert rules, unit-tested with `promtool`. Alertmanager groups, inhibits and routes them by severity to Slack.

## Architecture overview

The diagram shows the two paths side by side. They share only the source repository and the Dockerfiles. Detailed diagrams for each boundary are in [ARCHITECTURE.md](ARCHITECTURE.md).

```mermaid
flowchart TB
    DEV["Developer"] -->|"git push / pull request"| GH["GitHub repository<br/>ananthu-sunil/sitepulse"]

    subgraph AWSPATH["Path 1: AWS deployment (Terraform + Docker Compose)"]
        direction TB
        GHA["GitHub Actions<br/>validate, publish, deploy"]
        ECR["Amazon ECR<br/>server, worker, client images"]
        SSM["AWS Systems Manager<br/>Run Command"]
        subgraph VPC["VPC"]
            EC2["EC2 host<br/>Docker Compose:<br/>client, server, worker"]
            RDS[("RDS PostgreSQL 17<br/>private subnets")]
        end
        CW["CloudWatch<br/>logs, alarms, dashboard"]
        GHA -->|"OIDC role: push"| ECR
        GHA -->|"OIDC role: send command"| SSM
        SSM --> EC2
        ECR -->|"pull by commit SHA"| EC2
        EC2 --> RDS
        EC2 -.-> CW
    end

    subgraph K8SPATH["Path 2: Kubernetes deployment (local Kind cluster)"]
        direction TB
        ARGO["Argo CD"]
        subgraph KIND["Kind cluster"]
            APPNS["namespace sitepulse<br/>PostgreSQL, migration Job,<br/>server, worker, client"]
            OBSNS["namespace observability<br/>Prometheus, kube-state-metrics,<br/>Grafana, Alertmanager"]
        end
        SLACK["Slack"]
        ARGO -->|"Helm chart"| APPNS
        ARGO -->|"Helm chart"| OBSNS
        OBSNS -->|"scrape"| APPNS
        OBSNS -.->|"alerts"| SLACK
    end

    GH --> GHA
    GH -->|"Argo CD polls main"| ARGO
```

## Technology stack

Each row was checked against the repository.

| Category | Technologies |
|---|---|
| Application | TypeScript, Node.js 24, React 19, Vite, React Router, Express 5, `pg`, Zod, undici |
| Database | PostgreSQL (17 on RDS, in CI and on Kind; 18.4 in the local Compose file) |
| Testing | Vitest, Supertest, Testing Library, a real PostgreSQL test database |
| Containerization | Docker (multi-stage builds), Docker Compose |
| CI/CD | GitHub Actions, GitHub OIDC, `docker/build-push-action`, Buildx |
| AWS | EC2 (Amazon Linux 2023), RDS, ECR, IAM, Systems Manager (Run Command, Parameter Store, Session Manager), CloudWatch, SNS, S3 (Terraform state), VPC |
| Infrastructure as Code | Terraform with the AWS provider, S3 remote state with native locking, `terraform test` |
| Kubernetes | Kubernetes, Kind, Helm, `kubectl` |
| GitOps | Argo CD |
| Observability | Prometheus, kube-state-metrics, Grafana, Alertmanager, Slack incoming webhook, `@prometheus-io/client`, `promtool`, `amtool` |
| Web / networking | Nginx (static files, `/api` reverse proxy, CSP and security headers) |

Not present, so not claimed: a load balancer, NAT gateway, HTTPS/TLS termination for the application, EKS, Ingress controller, Prometheus Operator, or Prometheus and Grafana on AWS.

## Infrastructure and deployment

### AWS production deployment

Terraform creates the network, EC2 host, RDS instance, IAM and CloudWatch resources. A push to `main` runs `.github/workflows/ecr-publish.yml`. The workflow validates the commit, pushes images tagged with the full commit SHA to ECR, then asks the instance to deploy that SHA through an SSM Run Command document. A script on the host pulls the images, runs migrations, starts the containers and checks `/api/ready`.

Full walkthrough: [AWS-DEPLOYMENT.md](AWS-DEPLOYMENT.md).

### Local Kubernetes deployment

A Kind cluster runs the application from a Helm chart. Argo CD watches `main` and keeps the cluster equal to Git. A second Argo CD Application deploys Prometheus, kube-state-metrics, Grafana and Alertmanager into a separate namespace under a separate, more restricted project. Images are built locally and loaded into Kind. There is no registry, cloud cluster or ingress involved.

Full walkthrough: [KUBERNETES-GITOPS.md](KUBERNETES-GITOPS.md) and [OBSERVABILITY.md](OBSERVABILITY.md).

## Documentation index

| Document | What it covers |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | Diagrams for the application, AWS, CI/CD, Kubernetes and observability boundaries |
| [IMPLEMENTATION.md](IMPLEMENTATION.md) | Monorepo, API, worker, scanner, migrations, Dockerfiles, Compose, configuration |
| [AWS-DEPLOYMENT.md](AWS-DEPLOYMENT.md) | Terraform, network, EC2, RDS, ECR, IAM, OIDC, SSM, deployment sequence, CloudWatch, lifecycle |
| [KUBERNETES-GITOPS.md](KUBERNETES-GITOPS.md) | Kind, Helm charts, Argo CD projects and applications, sync behavior, data-protection precautions |
| [OBSERVABILITY.md](OBSERVABILITY.md) | Metrics, Prometheus, Grafana, Alertmanager, Slack, what was and was not tested |
| [ENGINEERING-DECISIONS.md](ENGINEERING-DECISIONS.md) | Thirteen decisions with context, options, reasoning and trade-offs |
| [CHALLENGES-AND-LEARNINGS.md](CHALLENGES-AND-LEARNINGS.md) | Problems found in the repository history and documentation, and what they taught me |

## Verification status

Interviewers will ask what was actually run, so this table separates automated checks from manual verification. It is taken from the SitePulse repository's own documentation, and the "Confirm" rows are claims I still need to check against my own records.

| Area | Status | Basis |
|---|---|---|
| Application tests, type checks, builds | Automated on every pull request | `ci.yml` |
| Docker Compose end-to-end | Verified manually | SitePulse README, "Current Project Status" |
| Helm chart on Kind | Verified manually | `infra/helm/sitepulse/README.md`, "Verified on Kind" |
| Argo CD with the application chart | Verified on a throwaway Kind cluster, with the Application pointed at a test branch | `infra/argocd/README.md`, "What was tested" |
| Prometheus and kube-state-metrics through Argo CD | Verified on a throwaway Kind cluster | same document |
| Grafana and Alertmanager | Verified with Docker containers and Kubernetes-equivalent DNS names. A local HTTP server stood in for Slack | `infra/helm/observability/README.md`, "What was verified" |
| Slack delivery to a real workspace | Not recorded as verified in the repository | same document. **Confirm.** |
| Terraform | Offline validation and tests in CI. The core stack was applied to AWS | `terraform-ci.yml`, `infra/terraform/README.md` |
| End-to-end automated deployment on AWS (OIDC, SSM, deploy job) | The repository documentation was written before this ran and says it had not been run. **Confirm** the successful run | `docs/automated-deployment.md` |

## Source code

| Item | Link |
|---|---|
| Repository | [github.com/ananthu-sunil/sitepulse](https://github.com/ananthu-sunil/sitepulse) |
| Workflows | [`.github/workflows`](https://github.com/ananthu-sunil/sitepulse/tree/main/.github/workflows) |
| Terraform | [`infra/terraform`](https://github.com/ananthu-sunil/sitepulse/tree/main/infra/terraform), [`infra/state-bootstrap`](https://github.com/ananthu-sunil/sitepulse/tree/main/infra/state-bootstrap) |
| Helm charts | [`infra/helm`](https://github.com/ananthu-sunil/sitepulse/tree/main/infra/helm) |
| Argo CD manifests | [`infra/argocd`](https://github.com/ananthu-sunil/sitepulse/tree/main/infra/argocd) |
| Deployment scripts | [`scripts`](https://github.com/ananthu-sunil/sitepulse/tree/main/scripts) |

## Project status

SitePulse is a portfolio and learning project that I still maintain. Its repository history runs from July to December 2026.

- **AWS:** The AWS infrastructure was used to deploy and verify SitePulse. The infrastructure was subsequently shut down to avoid ongoing costs. Terraform configuration and deployment documentation are retained to support future recreation. No SitePulse endpoint is currently running on AWS.
- **Kubernetes:** The Kind environment is local and runs only when I start it.
- **Not implemented:** user authentication, deleting monitors and incident history are documented as unavailable in the SitePulse client README. The application serves plain HTTP and has no login, which is why the Terraform configuration restricts access to an allow-list of source addresses.

Gaps and unverified claims are listed in [CHALLENGES-AND-LEARNINGS.md](CHALLENGES-AND-LEARNINGS.md#known-limitations-and-unverified-areas).
