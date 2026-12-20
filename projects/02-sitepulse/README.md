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

Everything below exists in the repository. The [verification status table](#verification-status) says what was verified, and how, for each item.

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
- **Alerting.** Ten Prometheus alert rules, unit-tested with `promtool`. Alertmanager is configured to group, inhibit and route them by severity to Slack. Routing was tested against a stand-in receiver, and delivery to a real Slack workspace is not verified.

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

This table separates what was checked, how, and where the evidence is. Each row is one claim and is not combined with the others.

**Status terms.** *Verified in CI*: a passing GitHub Actions run. *Verified manually*: a human-run check, recorded in the SitePulse repository's documentation or confirmed by me, without a GitHub run behind it. *Implemented, runtime verification incomplete*: the configuration exists and is checked statically, but it was not shown working at run time. *Not verified*: no evidence of a successful run. *Not applicable*: the item does not exist on that path.

Evidence was taken from the SitePulse repository and its GitHub Actions history (workflow `ecr-publish.yml`, 20 runs inspected, last checked 20 December 2026), and from the SitePulse documentation.

| Area | Status | Evidence |
|---|---|---|
| Application tests, type checks and builds | Verified in CI | `ci.yml` runs on every pull request. The `validate` job of `ecr-publish.yml` repeats tests against PostgreSQL 17, type checks, builds and three image builds on every push to `main`, and passed for the commit that was last deployed (`ca5ce69`). |
| Docker Compose application verification | Verified manually | The SitePulse README records an end-to-end containerized run (migration, server, worker, client). No workflow covers a full Compose run. |
| AWS infrastructure provisioning | Verified manually | Terraform was applied by hand. The apply itself is not logged in GitHub. Indirect evidence: from 12 December 2026 the deploy job assumed the Terraform-created deployment role and sent an SSM command to the Terraform-created instance, which ran successfully. |
| ECR image publishing | Verified in CI | The `publish` job succeeded in at least 17 runs on `main`, pushing `server`, `worker` and `client` images tagged with the commit SHA through the OIDC publishing role. The last run (`ca5ce69`, 20 December 2026) succeeded. Two earlier runs on a feature branch failed while the OIDC role was being set up (October 2026). |
| AWS deployment automation (OIDC, SSM Run Command, host script) | Verified in CI | The `deploy` job succeeded in 13 runs, from the first automated deployment on 12 December 2026 (`4e5d75a`) to `ca5ce69` on 20 December 2026. For `ca5ce69` the job log shows the OIDC role assumed, one SSM command submitted, image pull, database migration, container start and `SSM status: Success, exit code: 0`, in 44 seconds. |
| Application health and readiness verification | Verified in CI | The deploy script's own check, `GET http://127.0.0.1:8080/api/ready` on the instance through Nginx, passed for `ca5ce69` ("passed the readiness check" in the log). This also shows the application reached the RDS database. It is an on-host check, not a request from outside. |
| Frontend dashboard verification | Verified manually | I opened the deployed dashboard (release `ca5ce69`) in a browser on port 8080 after the deployment. No screenshot or log of this step exists in the repository or in GitHub. |
| Kubernetes application deployment (Kind, Helm) | Verified manually | Install, upgrade, rollback and reinstall on Kind, recorded in `infra/helm/sitepulse/README.md`. CI lints and renders the chart and validates it against Kubernetes schemas (verified in CI). |
| Argo CD GitOps reconciliation | Verified manually | Recorded on a throwaway Kind cluster with the Application pointed at a test branch: adoption, Git change, self-heal, failing migration, recovery. Argo CD tracking `main` itself was not tested. CI validates the manifests. |
| Argo CD managing the AWS deployment | Not applicable | AWS uses GitHub Actions and SSM. Argo CD is used only on Kind. |
| Prometheus and kube-state-metrics | Verified manually | Deployed through Argo CD on a throwaway Kind cluster: four targets up, no RBAC errors, data kept across a restart. CI checks the configuration with `promtool` and unit-tests the alert rules. |
| Grafana dashboard | Implemented, runtime verification incomplete | CI validates the dashboard JSON and parses every query with a real Prometheus. At run time it was tested with Docker containers only: datasource and dashboard provisioned, 20 API and worker queries returned data. Not shown running in Kubernetes. The Kubernetes panels were not checked with real kube-state-metrics data. |
| Alertmanager configuration | Implemented, runtime verification incomplete | CI checks it with `amtool`. At run time it was tested with Docker containers and a local HTTP server standing in for Slack: routing, grouping, inhibition, silences and failed delivery behaved as designed. Not shown running in Kubernetes under Argo CD. |
| Real Slack notification delivery | Not verified | No evidence of a notification arriving in a real Slack workspace. The repository says no webhook was available when it was tested. |
| CloudWatch logs and alarms on AWS | Implemented, runtime verification incomplete | Terraform tests validate the configuration offline. The deployment logs contain no CloudWatch check, and I have no recorded observation of log streams, alarms or the dashboard. |

What the evidence does not establish: the Terraform apply and the browser check have no artifact in GitHub, and each rests on my own account. A successful `ecr-publish.yml` run does not show the application was reachable from outside the instance. That is covered only by the browser check.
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

- **AWS:** The AWS infrastructure was used to deploy and verify SitePulse. The latest release deployed there was `ca5ce69` (the frontend dashboard), on 20 December 2026. The infrastructure was subsequently shut down to avoid ongoing costs. Terraform configuration and deployment documentation are retained to support future recreation. No SitePulse endpoint is currently running on AWS, and the dashboard is not accessible. The shutdown is not visible in GitHub and rests on my own account.
- **Kubernetes:** The Kind environment is local and runs only when I start it.
- **Not implemented:** user authentication, deleting monitors and incident history are documented as unavailable in the SitePulse client README. The application serves plain HTTP and has no login, which is why the Terraform configuration restricts access to an allow-list of source addresses.

Gaps and unverified claims are listed in [CHALLENGES-AND-LEARNINGS.md](CHALLENGES-AND-LEARNINGS.md#known-limitations-and-unverified-areas).
