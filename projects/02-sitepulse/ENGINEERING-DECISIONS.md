# SitePulse Engineering Decisions

Thirteen design decisions, each with the context, the options, the choice, the reasoning, the trade-offs and what the decision taught me.

## How to read this document

Each decision tags its options by evidence:

- **Documented**: the repository records that the option was considered, rejected, or replaced, and why.
- **Retrospective**: a reasonable alternative that I am comparing now. The repository does not show that I evaluated it at the time. These are for interview discussion and are not historical claims.

The decision and reasoning are always taken from what the repository implements or documents. Source: [ananthu-sunil/sitepulse](https://github.com/ananthu-sunil/sitepulse), commit `ca5ce69`.

## Index

1. [TypeScript monorepo](#1-typescript-monorepo)
2. [PostgreSQL as the relational database](#2-postgresql-as-the-relational-database)
3. [Docker Compose for the AWS application deployment](#3-docker-compose-for-the-aws-application-deployment)
4. [EC2 instead of a managed container orchestrator](#4-ec2-instead-of-a-managed-container-orchestrator)
5. [Terraform for infrastructure provisioning](#5-terraform-for-infrastructure-provisioning)
6. [GitHub OIDC instead of static AWS credentials](#6-github-oidc-instead-of-static-aws-credentials)
7. [ECR for container image publishing](#7-ecr-for-container-image-publishing)
8. [SSM for deployment and configuration](#8-ssm-for-deployment-and-configuration)
9. [Kind for local Kubernetes](#9-kind-for-local-kubernetes)
10. [Helm for Kubernetes packaging](#10-helm-for-kubernetes-packaging)
11. [Argo CD for GitOps](#11-argo-cd-for-gitops)
12. [Separate Argo CD AppProjects](#12-separate-argo-cd-appprojects)
13. [Prometheus and Grafana for observability](#13-prometheus-and-grafana-for-observability)

---

## 1. TypeScript monorepo

**Context.** SitePulse has a UI, an API and a background worker. The API and the worker both need the same database access, the same scanner and the same connection-string handling.

**Options considered.**
- One package with everything. *(Retrospective)*
- Separate repositories per component. *(Retrospective)*
- npm workspaces with a shared library. **Chosen.**
- Keeping the repositories and scanner inside the server workspace. *(Documented in commit history: they began there and were moved into `backend/` in August 2026, before the worker was added.)*

**Decision.** Four npm workspaces: `backend` (shared library), `server`, `worker`, `client`, one lockfile, TypeScript throughout.

**Reasoning.** The server and worker are different processes with different lifecycles (request handling versus a timer loop) but one domain model. A shared library gives one implementation of repositories, scanning and migrations. The project README states the principle as "reuse without over-abstraction": shared functionality in the library, orchestration in the process that owns it.

**Trade-offs.** The server and worker consume the library's compiled output, so builds must run in order and Dockerfiles copy several `package.json` files to get a stable `npm ci` layer. The monorepo also couples release cadence: a client change and a worker change ship from one commit.

**What I learned.** Package boundaries need to be established early and enforced by the build. The repository history includes a day of fixes (`fix broken architecture`, `establish backend package boundary`) after the boundary was wrong. See [challenge 1](CHALLENGES-AND-LEARNINGS.md#1-the-shared-backend-boundary-had-to-be-rebuilt).

---

## 2. PostgreSQL as the relational database

**Context.** Scan results are append-heavy, queried by target and time window, with a foreign key between targets and scans and a need for transactional schema changes.

**Options considered.**
- PostgreSQL. **Chosen.**
- SQLite or a document or key-value store. *(Retrospective)*

**Decision.** PostgreSQL via the `pg` driver with hand-written SQL, locally in Compose and Kubernetes and as Amazon RDS in production.

**Reasoning.** A relational model fits targets and scans. Transactional DDL lets each migration run in a transaction and roll back on failure. The project tests against a real PostgreSQL instance rather than mocks, so it verifies SQL and constraints. RDS provides backups and managed patching, and PostgreSQL is available in every environment used.

**Trade-offs.** A separate database server needs credentials, networking and migrations in every environment. There is no ORM, so SQL is written and reviewed by hand. The scan table grows without a retention policy in the repository.

**What I learned.** Environment version drift is real. Production and CI run PostgreSQL 17 on purpose, while local Compose stays at 18.4 because a 17 server cannot open a data directory that 18 created. CI against the production major version is what catches a feature that works only on 18.

---

## 3. Docker Compose for the AWS application deployment

**Context.** The application is three containers plus a database. Production needed to run them with restarts, health checks, a secret and log shipping, with the database external (RDS).

**Options considered.**
- Docker Compose on one host. **Chosen.**
- A managed container orchestrator. *(Documented as not created: the Terraform README lists EKS among the things not created.)*
- Running Node processes directly under systemd. *(Retrospective)*

**Decision.** `compose.prod.yml` on one EC2 instance. No database container.

**Reasoning.** It uses the same images CI already builds, and the same Compose model that I use locally. `restart: unless-stopped`, a healthcheck gating the client, a 30-second stop grace period and the awslogs driver cover what a single-host deployment needs. The file also encodes the secret mechanism (file-backed Compose secret) in a reviewable form.

**Trade-offs.** One host is a single point of failure. Deployments are not rolling. There is a window while containers are recreated, and rollback means redeploying an old SHA. There is no scheduler and no autoscaling.

**What I learned.** Details such as `:?` required-variable syntax and a `migration` service in an `ops` profile make a Compose file safer. A missing variable should be an error, and the migration step should run only when the deploy script asks.

---

## 4. EC2 instead of a managed container orchestrator

**Context.** This is a personal project with a budget. The repository's runbooks repeatedly weigh cost.

**Options considered.**
- One EC2 instance with Docker Compose. **Chosen.**
- Amazon ECS or EKS. *(Retrospective for ECS. EKS is documented only as "not created".)*
- A NAT Gateway for a private instance. *(Documented: rejected because it adds roughly one instance's worth of monthly cost.)*

**Decision.** A `t3.small` in a public subnet with a public IPv4 address, RDS `db.t4g.micro` Single-AZ, no NAT Gateway, no load balancer.

**Reasoning.** The documented cost rationale is that a NAT Gateway is only needed for instances without a public IP, so the instance gets one and reaches AWS APIs directly. Access is restricted by a security group allow-list and there is no SSH. An ALB, ACM and Route 53 are listed as not created.

**Trade-offs.** No HTTPS, no high availability, no multi-AZ database, and the application is exposed on port 8080 from an allow-list, with no authentication. The setup is not suitable for real production traffic and is accurately called production-style.

**What I learned.** Designing for cost changes the network architecture, not just the instance size. Removing the NAT Gateway forced a documented security reasoning: no inbound path except one port from known addresses, outbound limited to ports 443, 80 and 5432. It also exposed a limitation I recorded: the worker cannot scan sites on other ports.

---

## 5. Terraform for infrastructure provisioning

**Context.** The infrastructure includes a network, compute, a database, IAM, monitoring and a deployment path. It needed to be reviewable, repeatable and removable.

**Options considered.**
- Terraform. **Chosen.**
- Manual console setup, or CloudFormation. *(Retrospective)*

**Decision.** Terraform with an S3 remote backend using native locking, a separate bootstrap root for the state bucket, committed provider lock file, and offline `terraform test` suites.

**Reasoning.** The shutdown and reactivation runbook is the strongest evidence: a destroy followed by a rebuild from Git is only credible with infrastructure as code. State in a versioned, encrypted, non-public bucket with `prevent_destroy` means the record survives the infrastructure it describes.

**Trade-offs.** State is sensitive and needs care. The bootstrap root keeps local state by design, which must be backed up. Some resources (ECR, the publishing role, the SSM parameter) live outside Terraform, so recreation is not fully one command. The `terraform test` suite uses a mocked provider, so it checks configuration properties and not AWS behavior.

**What I learned.** Applying is a separate, deliberate act from validating. CI never plans or applies. Also, a destroy has its own failure modes ([challenge 7](CHALLENGES-AND-LEARNINGS.md#7-terraform-destroy-failed-on-rds-deletion-protection)).

---

## 6. GitHub OIDC instead of static AWS credentials

**Context.** GitHub Actions must push images and trigger deployments in AWS.

**Options considered.**
- Long-lived IAM access keys stored as GitHub secrets. *(Documented as the thing avoided: "no AWS access keys anywhere".)*
- OIDC role assumption. **Chosen.**

**Decision.** Two OIDC roles. The publishing role pushes to ECR. The deployment role, defined in Terraform, trusts exactly the `main` branch of this repository and can send one SSM document to one instance.

**Reasoning.** Static keys do not expire, and a leak grants access until someone notices and rotates. OIDC tokens are per run and short-lived, and the trust policy states what is allowed in the claim (audience and an exact subject). Separating roles by job limits each to its task, and the `validate` job has no `id-token` permission, so unreviewed pull-request code never obtains AWS credentials.

**Trade-offs.** The trust policy depends on the exact subject format, which is easy to get wrong. Debugging goes through STS errors. The repository records `debug` workflows added while getting the first role working. The deployment role's `ssm:GetCommandInvocation` must be `*`. Because `main` was not branch-protected, anyone able to push to `main` could deploy.

**What I learned.** Least privilege needs a custom SSM document. IAM cannot restrict what a command does, so the role must not be allowed to run an arbitrary shell command. Pushing the restriction into the document's parameter patterns closes that gap.

---

## 7. ECR for container image publishing

**Context.** The EC2 host needs images, and a deployment should be exactly reproducible.

**Options considered.**
- Build on the host. *(Retrospective)*
- Another registry. *(Retrospective)*
- Amazon ECR. **Chosen.**

**Decision.** Three ECR repositories. Images tagged with the full commit SHA plus `latest`. Deployments reference only the SHA.

**Reasoning.** ECR sits inside the same IAM boundary as the rest of the stack: the instance pulls with its role (`AmazonEC2ContainerRegistryReadOnly`) and CI pushes with an OIDC role, with no registry credentials to manage. SHA tags tie a running container to one commit and make rollback a redeploy of an older tag. Project 01 used ECR as well, so this extends a pattern.

**Trade-offs.** Image storage is billed per GB and survives infrastructure shutdown. The repositories are not defined in this repository's Terraform. The workflow still pushes `latest`, which is unused for deployment.

**What I learned.** Mutable tags are a convenience for humans. A deployment should depend on an immutable reference.

---

## 8. SSM for deployment and configuration

**Context.** The host needs a secret, a way to receive deployment instructions and a way for operators to get a shell. There is no SSH.

**Options considered.**
- SSH from CI with a key. *(Documented as avoided: no key pair, no port 22.)*
- Secrets Manager for the application's database URL. *(Retrospective. It is used for the RDS master password.)*
- Systems Manager Run Command, Session Manager and Parameter Store SecureString. **Chosen.**

**Decision.** Parameter Store holds the application's database URL. Run Command with a custom document delivers deployments. Session Manager provides operator access.

**Reasoning.** The host already has an outbound path to SSM and an instance role, so nothing inbound is needed. A SecureString is KMS-encrypted, access-controlled by IAM and audited. The repository documents that the RDS master password rotates every seven days while the application URL must be stable, which is why a separate application user and parameter exist. GitHub never sees the URL.

**Trade-offs.** The parameter and the database user are created by hand, outside Terraform, to keep the password out of state. SSM output is capped at 24,000 characters. A reboot needs a systemd unit to rebuild the secret file before Docker starts. The secret file is plain text on tmpfs and is readable by root.

**What I learned.** Secret handling is a lifecycle: creation, delivery, rotation, replacement, reboot and failure. The atomic `rename` and the "migrate with a candidate secret before swapping" step came from asking what happens at each of those points.

---

## 9. Kind for local Kubernetes

**Context.** I wanted real Kubernetes practice without cloud cost or a long-lived cluster.

**Options considered.**
- Kind. **Chosen.**
- Minikube, k3d, or EKS. *(Retrospective. EKS is documented as not part of this work.)*

**Decision.** A one-node Kind cluster, node image pinned by digest, bound to localhost.

**Reasoning.** Kind runs a real control plane in Docker and can be deleted and recreated. The same Dockerfiles produce the images, loaded with `kind load docker-image`, so no registry is needed.

**Trade-offs.** It is single-node and local. There is no real load balancer, ingress or cloud storage, and nothing proves multi-node behavior. Images use a fixed `:kind` tag, so application changes need a manual rebuild, load and restart. It also depends on Docker Desktop, which was slow enough to break cluster creation.

**What I learned.** Environment defaults are not neutral. Raising kubeadm's timeouts took cluster creation from failing in 5 of 7 attempts to 4 of 4 succeeding, and the pinned image makes the cluster the same on every machine.

---

## 10. Helm for Kubernetes packaging

**Context.** The plain manifests worked but had manual ordering and no parameterization.

**Options considered.**
- Keep plain manifests. *(Documented: they remain in `infra/kubernetes/local` with the ordering warning.)*
- Kustomize. *(Retrospective)*
- Helm. **Chosen.**

**Decision.** Two charts, `sitepulse` and `observability`, with `values.yaml` and `values-kind.yaml`.

**Reasoning.** Helm gives one unit of installation with values, and Argo CD supports it natively. Ordering is handled by init containers inside the chart (wait for PostgreSQL, wait for migrations, wait for the server), so it works with plain Helm and under Argo CD. The chart lints strictly and renders in CI.

**Trade-offs.** Resource names are fixed rather than release-derived, so only one release fits per namespace. Templating adds indirection compared with plain YAML.

**What I learned.** A Helm hook cannot express "after the database, before the app". A pre-install hook runs before PostgreSQL exists and a post-install hook runs after the app. Waiting inside the cluster is more robust than relying on creation order.

---

## 11. Argo CD for GitOps

**Context.** After Helm, deployments were still commands run by me. I wanted the cluster to follow Git and to detect drift.

**Options considered.**
- Continue with `helm upgrade` by hand. *(Documented as the previous stage.)*
- Flux. *(Retrospective)*
- Argo CD. **Chosen.**

**Decision.** Argo CD v3.6.6 with two Applications on `main`, automated sync with prune and self-heal, sync waves for ordering, and the migration Job as a Sync hook.

**Reasoning.** The repository's own framing: CI never touches the cluster, and Argo CD is the only thing that should. Self-heal gives a visible demonstration of reconciliation, and a rollback becomes a `git revert`.

**Trade-offs.** Argo CD uses `helm template`, so there are no Helm releases and `helm upgrade` is off limits on those namespaces. Polling takes up to about three minutes. Aggressive automation needs guardrails: no finalizer, `PruneLast`, and `Prune=false` on every PVC. Local images with a fixed tag mean a code change is not visible to Git.

**What I learned.** Sync hooks and `helm template` behave differently from `helm install`. A Job whose name never changes fails on image updates unless it is recreated each sync, which is the reason for the `BeforeHookCreation` hook policy.

---

## 12. Separate Argo CD AppProjects

**Context.** kube-state-metrics needs a ClusterRole and ClusterRoleBinding. The application chart needs no cluster-scoped objects.

**Options considered.**
- One project for both. *(Retrospective)*
- One project per Application. **Chosen. Documented in the manifest comments.**

**Decision.** `sitepulse` allows no cluster-scoped kinds. `sitepulse-observability` allows only ClusterRole and ClusterRoleBinding. Each is limited to one source repository and one namespace, and neither can manage Secrets or create Namespaces.

**Reasoning.** The documented intent is that the application project keeps its empty `clusterResourceWhitelist`. If an application chart is compromised or mistaken, it cannot create cluster-wide permissions.

**Trade-offs.** Two projects to maintain. Adding a new resource kind requires a deliberate change to the project in Git. Namespaces and Secrets are manual prerequisites, which makes first-time setup longer.

**What I learned.** The permission boundary belongs in the GitOps controller's configuration, not only in review discipline. CI also checks it, since a policy script verifies the projects against the rendered manifests.

---

## 13. Prometheus and Grafana for observability

**Context.** The application needed measurable behavior: request rate and latency, scan outcomes, and whether the worker is alive or merely stuck.

**Options considered.**
- Prometheus, kube-state-metrics, Grafana and Alertmanager without an operator. **Chosen.**
- The Prometheus Operator or `kube-prometheus-stack`. *(Documented as deliberately not used: "no Prometheus Operator, no PrometheusRule CRD".)*
- CloudWatch only. *(Used on AWS. Retrospective as an alternative on Kubernetes.)*

**Decision.** In-application metrics with `@prometheus-io/client`. A plain Prometheus configuration with static scrape targets, native alert rules, a Git-provisioned Grafana dashboard and Alertmanager routing to Slack.

**Reasoning.** Without an operator there are no CRDs, the Argo CD project stays small, and the configuration is readable end to end. Separating Prometheus, Grafana and Alertmanager keeps responsibilities clear: evaluate, visualize, notify. The heartbeat metric exists because a scan timestamp cannot separate "stuck" from "idle".

**Trade-offs.** Static targets do not discover new Pods or replicas. There is no CPU or memory monitoring because no node exporter or cAdvisor scrape is configured. Alertmanager's silences are lost on a new Pod. The stack monitors the local cluster only, and AWS has CloudWatch alarms but no application metrics.

**What I learned.** Alert quality matters as much as coverage. The `for` periods, minimum-traffic conditions and inhibition rules exist so that alerts mean something. Unit-testing alert rules with `promtool`, including the cases that must stay silent, is what makes that claim checkable.
