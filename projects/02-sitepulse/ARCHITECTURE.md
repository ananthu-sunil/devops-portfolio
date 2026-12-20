# SitePulse Architecture

This document describes the architecture as implemented in the [SitePulse repository](https://github.com/ananthu-sunil/sitepulse) at commit `ca5ce69`. It is organized by boundary: the application, the AWS deployment, the CI/CD pipeline, the Kubernetes deployment and the observability stack.

Back to the [project overview](README.md).

## Contents

1. [The two deployment paths](#1-the-two-deployment-paths)
2. [Application architecture](#2-application-architecture)
3. [AWS production architecture](#3-aws-production-architecture)
4. [CI/CD architecture](#4-cicd-architecture)
5. [Kubernetes architecture](#5-kubernetes-architecture)
6. [Observability architecture](#6-observability-architecture)
7. [Trust boundaries and exposure](#7-trust-boundaries-and-exposure)

---

## 1. The two deployment paths

SitePulse deploys in two unrelated ways. The same container images are built from the same Dockerfiles, and nothing else is shared at run time.

| | AWS | Kubernetes |
|---|---|---|
| Infrastructure | Terraform: VPC, EC2, RDS, IAM, CloudWatch | Kind cluster on a workstation |
| Workload runtime | Docker Compose on one EC2 instance | Kubernetes Deployments and a Job |
| Database | RDS PostgreSQL 17 (private subnets) | PostgreSQL 17 Pod with a PVC |
| Deployment trigger | Push to `main`, GitHub Actions, SSM Run Command | Argo CD syncs Helm charts from `main` |
| Images | Pulled from Amazon ECR by commit SHA | Built locally, tagged `:kind`, loaded into Kind |
| Monitoring | CloudWatch | Prometheus, Grafana, Alertmanager |

Argo CD does not deploy to AWS, and Prometheus and Grafana are not deployed on AWS.

---

## 2. Application architecture

The application is five processes with distinct responsibilities. The client's Nginx is the only component a user reaches directly. The worker is not an HTTP service: it reads targets from PostgreSQL, scans them and writes results back.

```mermaid
flowchart LR
    USER["User / browser"]

    subgraph APP["SitePulse application"]
        direction LR
        NGINX["Client container<br/>Nginx serves the React SPA<br/>proxies /api/* to the server"]
        SERVER["Server<br/>Express 5 API :3000<br/>/health /ready /metrics<br/>/targets endpoints"]
        WORKER["Worker<br/>scheduler and scan cycle<br/>metrics :9464"]
        BACKEND["@sitepulse/backend<br/>shared library: repositories,<br/>scanner, SSRF-safe fetch,<br/>health calculation, migrations"]
        MIGRATE["Migration step<br/>backend/dist/db/migrate-cli.js"]
        DB[("PostgreSQL<br/>monitored_targets, scans,<br/>schema_migrations")]
    end

    SITES["External monitored websites"]

    USER -->|"HTTP"| NGINX
    NGINX -->|"/api/*"| SERVER
    SERVER -->|"SQL"| DB
    WORKER -->|"SQL: list active targets,<br/>insert scan results"| DB
    WORKER -->|"validated HTTP GET"| SITES
    MIGRATE -->|"apply pending SQL"| DB
    SERVER -. "imports" .-> BACKEND
    WORKER -. "imports" .-> BACKEND
    MIGRATE -. "part of" .-> BACKEND
```

**Request flow.** The browser loads the static SPA from Nginx. API calls go to `/api/...`. Nginx strips the prefix and forwards to `server:3000`. The server validates input with Zod, queries PostgreSQL and returns JSON. Nginx deliberately returns 404 for `/api/metrics`, so the metrics endpoint is reachable only from inside the container network or cluster.

**Data flow.** The worker runs a scan cycle on a timer. It lists active targets, scans each one, and inserts a row in `scans` (HTTP status, response time, availability, or an error code). The server never scans anything. It reads that history to answer `/targets/:id/scans` and `/targets/:id/status`.

**Shared code.** The server, worker and migration CLI all import `@sitepulse/backend`. Database access, the scanner and the connection-string resolver exist once.

Component details are in [IMPLEMENTATION.md](IMPLEMENTATION.md).

---

## 3. AWS production architecture

The diagram shows only what `infra/terraform` creates, plus the resources it depends on but does not create (marked as such). There is no load balancer, NAT gateway, VPC endpoint, Elastic IP, HTTPS listener or DNS record.

```mermaid
flowchart TB
    INTERNET(("Internet"))
    ALLOWED["Operator / allowed CIDRs<br/>TCP 8080 only"]
    GITHUB["GitHub Actions<br/>OIDC"]

    subgraph REGION["AWS region ap-south-2"]
        ECR["Amazon ECR<br/>sitepulse/server, worker, client<br/>created outside Terraform"]
        SSMSVC["Systems Manager<br/>Run Command, Session Manager"]
        PARAM["SSM Parameter Store<br/>SecureString database-url<br/>created by hand"]
        IAMROLES["IAM<br/>EC2 instance role<br/>GitHub deploy role"]
        CWL["CloudWatch<br/>4 log groups, 4 alarms,<br/>1 dashboard"]
        SNS["SNS topic<br/>email subscription"]

        subgraph VPC["VPC (Terraform) with Internet Gateway"]
            subgraph PUB["Public subnet, one AZ"]
                SGAPP["Security group: app<br/>in: 8080 from allowed CIDRs<br/>out: 443, 80, 5432 to database SG"]
                EC2["EC2 t3.small, Amazon Linux 2023<br/>IMDSv2 required, no SSH, no key pair<br/>Docker Compose: client, server, worker"]
            end
            subgraph PRIV["Two private subnets, two AZs, no internet route"]
                SGDB["Security group: database<br/>in: 5432 from app SG only"]
                RDS[("RDS PostgreSQL 17<br/>db.t4g.micro, Single-AZ<br/>encrypted, not public")]
            end
        end
    end

    ALLOWED -->|"TCP 8080"| EC2
    INTERNET -->|"HTTPS: monitored sites"| EC2
    EC2 -->|"TCP 5432, TLS"| RDS
    EC2 -->|"image pull, HTTPS"| ECR
    EC2 -->|"GetParameter, HTTPS"| PARAM
    EC2 -->|"SSM agent, HTTPS"| SSMSVC
    EC2 -->|"awslogs driver"| CWL
    CWL -->|"alarms"| SNS
    GITHUB -->|"send command"| SSMSVC
    GITHUB -->|"push images"| ECR
    IAMROLES -.-> EC2
```

| Element | As implemented |
|---|---|
| VPC | One VPC, DNS support and hostnames enabled. The CIDR is a variable (default `10.20.0.0/16`). |
| Subnets | One public subnet and two private subnets in different Availability Zones. The private route table has no routes beyond the VPC. |
| Internet access | An Internet Gateway on the public route table. The EC2 instance has a public IPv4 address and reaches AWS APIs and monitored sites directly. This is why no NAT Gateway exists. |
| Security groups | `app`: inbound 8080 from `allowed_app_cidrs` only (empty by default, meaning nobody), outbound 443, 80 and 5432 to the database group. `database`: inbound 5432 from the `app` group only. No SSH rule anywhere. |
| EC2 | One x86_64 Amazon Linux 2023 instance with an encrypted gp3 root volume. IMDSv2 is required with hop limit 1, so containers cannot read the instance role credentials. |
| RDS | PostgreSQL 17, private, Single-AZ, encrypted, automated backups. The master password is generated and managed by RDS in Secrets Manager. The application uses a separate database user. |
| Access | Session Manager replaces SSH. The application is plain HTTP on port 8080, restricted by source address because it has no authentication. |

Single-AZ RDS and a single EC2 host are cost decisions, not availability designs. See [ENGINEERING-DECISIONS.md](ENGINEERING-DECISIONS.md#4-ec2-instead-of-a-managed-container-orchestrator).

Details: [AWS-DEPLOYMENT.md](AWS-DEPLOYMENT.md).

---

## 4. CI/CD architecture

Pull requests run validation only. A push to `main` runs a three-job workflow: validate, publish, deploy. Publish and deploy use two different OIDC-assumed roles.

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Developer
    participant GH as GitHub
    participant PR as ci.yml and terraform-ci.yml
    participant WF as ecr-publish.yml
    participant STS as AWS STS
    participant ECR as Amazon ECR
    participant SSM as SSM Run Command
    participant EC2 as EC2 host
    participant RDS as RDS

    Dev->>GH: open pull request
    GH->>PR: tests, type checks, image builds, Helm, Argo CD, Terraform checks
    PR-->>GH: no AWS credentials involved
    Dev->>GH: merge to main
    GH->>WF: job validate (tests, typecheck, builds, no AWS access)
    WF->>STS: job publish: OIDC token, AssumeRoleWithWebIdentity
    STS-->>WF: temporary credentials, publishing role
    WF->>ECR: push server, worker, client tagged with commit SHA and latest
    WF->>STS: job deploy: OIDC token, deployment role
    STS-->>WF: temporary credentials, deployment role
    WF->>SSM: SendCommand, document sitepulse-production-deploy, sha, region, registry
    SSM->>EC2: run /opt/sitepulse/scripts/deploy-production.sh
    EC2->>ECR: pull images by SHA
    EC2->>RDS: run migrations with the new credential file
    EC2->>EC2: docker compose up server, worker, client
    EC2->>EC2: GET /api/ready through Nginx on :8080
    EC2-->>SSM: exit code and output
    SSM-->>WF: polled by scripts/ci/ssm-deploy.sh
```

**Why OIDC.** Static AWS access keys stored as GitHub secrets never expire, can be copied from a log or a fork's misconfiguration, and tie CI to a human or IAM user. With OIDC, each workflow run receives a short-lived signed token that names the repository, branch and workflow. AWS exchanges it for temporary credentials only if the role's trust policy matches. The deployment role trusts exactly one subject, the `main` branch of this repository. Pull requests, other branches, tags and forks cannot assume it. There are no AWS access keys in the repository or its configuration.

**What the deployment role can do.** Send one SSM document to one instance, and read command status. It cannot use `AWS-RunShellScript`, read the database parameter, or touch ECR, EC2, RDS or IAM. The document accepts only a 40-character SHA, a region string and an ECR registry name, each validated by pattern before anything runs on the host.

**GitHub never sees the database URL.** The host script reads it from Parameter Store using the instance role.

**Concurrency and failure behavior.** A concurrency group serializes deployments without cancelling a running one. There is no automatic rollback. To go back, I re-run an earlier workflow run, which redeploys that commit's images, after checking that migrations are compatible (they are never undone).

Details: [AWS-DEPLOYMENT.md](AWS-DEPLOYMENT.md#7-deployment-automation).

---

## 5. Kubernetes architecture

Everything here runs on one Kind node on my workstation. Two Argo CD Applications deploy two Helm charts into two namespaces. Each Application has its own AppProject, and the observability project is the only one allowed to create cluster-scoped resources.

```mermaid
flowchart TB
    GITREPO["GitHub repository, main branch<br/>infra/helm/sitepulse<br/>infra/helm/observability<br/>infra/argocd"]

    subgraph KIND["Kind cluster 'sitepulse' (one node, localhost only)"]
        subgraph ARGONS["namespace argocd"]
            REPO["repo-server<br/>helm template"]
            CTRL["application-controller<br/>compare, sync, self-heal, prune"]
            PROJ1["AppProject sitepulse<br/>no cluster-scoped kinds,<br/>5 namespaced kinds"]
            PROJ2["AppProject sitepulse-observability<br/>ClusterRole, ClusterRoleBinding only"]
            APP1["Application sitepulse<br/>values-kind.yaml"]
            APP2["Application sitepulse-observability"]
        end

        subgraph APPNS["namespace sitepulse (wave order)"]
            direction LR
            CM["ConfigMaps<br/>wave -1"] --> PG["PostgreSQL<br/>Deployment, Service, PVC<br/>wave 0"]
            PG --> JOB["Migration Job<br/>Sync hook, wave 1"]
            JOB --> SRV["server and worker<br/>wave 2"]
            SRV --> CLI["client, NodePort 30080<br/>wave 3"]
            SEC1["Secret sitepulse-database<br/>created by hand"]
        end

        subgraph OBSNS["namespace observability"]
            OBS["Prometheus, kube-state-metrics,<br/>Grafana, Alertmanager<br/>PVCs for Prometheus and Grafana"]
            SEC2["Secrets grafana-admin,<br/>alertmanager-slack<br/>created by hand"]
        end
    end

    BROWSER["Browser<br/>127.0.0.1:8080"]

    GITREPO -->|"poll about every 3 min"| REPO
    REPO --> CTRL
    PROJ1 -.->|"constrains"| APP1
    PROJ2 -.->|"constrains"| APP2
    CTRL --> APP1
    CTRL --> APP2
    APP1 -->|"sync"| APPNS
    APP2 -->|"sync"| OBSNS
    OBSNS -->|"scrape server and worker-metrics Services"| APPNS
    BROWSER -->|"Kind port mapping"| CLI
```

Key points:

- **Packaging versus reconciliation.** Helm packages the manifests. Argo CD renders them with `helm template` and applies them continuously. There is no Helm release for an Argo CD-managed app.
- **Application and observability are separate.** Different charts, namespaces, Applications and AppProjects. A failure or permission change in one does not touch the other.
- **Secrets are outside Git.** Namespaces and Secrets are created by hand. The AppProjects do not even permit Argo CD to manage Secrets.
- **Images** are built locally with fixed `:kind` tags and loaded into the node with `kind load docker-image`, with `imagePullPolicy: Never`.

Details: [KUBERNETES-GITOPS.md](KUBERNETES-GITOPS.md).

---

## 6. Observability architecture

Two kinds of metrics reach Prometheus. **Application metrics** come from the instrumented API and worker. **Kubernetes state metrics** come from kube-state-metrics, which turns object state (Pod phase, replicas, restarts, PVC status) into metrics. kube-state-metrics does not measure CPU or memory, and no cAdvisor or node exporter is deployed.

```mermaid
flowchart LR
    subgraph SPNS["namespace sitepulse"]
        API["server :3000/metrics<br/>HTTP request metrics<br/>Node.js process metrics"]
        WRK["worker-metrics :9464/metrics<br/>scan outcome, duration, heartbeat<br/>Node.js process metrics"]
    end

    subgraph OBS["namespace observability"]
        KSM["kube-state-metrics :8080<br/>Kubernetes object state"]
        PROM["Prometheus<br/>scrape every 15s<br/>evaluate 10 alert rules<br/>7d retention, 2Gi PVC"]
        GRAF["Grafana<br/>provisioned datasource<br/>and dashboard"]
        AM["Alertmanager<br/>group, inhibit, route"]
    end

    K8SAPI["Kubernetes API"]
    SLACK["Slack incoming webhook"]
    HUMAN["Operator"]

    K8SAPI -->|"list and watch, read-only"| KSM
    PROM -->|"scrape"| API
    PROM -->|"scrape"| WRK
    PROM -->|"scrape"| KSM
    GRAF -->|"PromQL queries"| PROM
    PROM -->|"firing alerts"| AM
    AM -->|"notifications"| SLACK
    HUMAN -->|"port-forward"| GRAF
```

Prometheus stores and evaluates. Grafana only visualizes. Alertmanager owns routing and notification. Grafana does not evaluate or send these alerts.

On AWS the equivalent signal is CloudWatch: container logs, four infrastructure alarms and one dashboard. The application metrics endpoints exist on AWS too, but nothing scrapes them there.

Details: [OBSERVABILITY.md](OBSERVABILITY.md).

---

## 7. Trust boundaries and exposure

| Surface | Exposure | Control |
|---|---|---|
| Application on AWS | TCP 8080 from allowed CIDRs only | Security group. The app is HTTP-only with no login. |
| Server `/metrics` | Container network or cluster only | Nginx returns 404 for `/api/metrics` in every spelling. CI tests eleven variants. |
| Worker `/metrics` | Not published | No host port in Compose. ClusterIP Service in Kubernetes. |
| Database on AWS | Reachable only from the app security group | Private subnets, no internet route, not publicly accessible. |
| Database credential on AWS | Never in Git, images, container environment or GitHub | SecureString parameter, tmpfs file, read-only bind mount. |
| Outbound scanning | The worker fetches user-supplied URLs | SSRF protection: address validation and connection pinning at every redirect hop. |
| Kubernetes UIs | Localhost only | `kubectl port-forward`. Every Service is ClusterIP except the client NodePort bound to 127.0.0.1. |
| Argo CD blast radius | Restricted per project | Whitelisted namespace, source repository and resource kinds. |
