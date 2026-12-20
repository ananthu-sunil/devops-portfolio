# SitePulse Challenges and Learnings

Real problems found in the SitePulse repository's history and documentation, each written as **Problem, Investigation, Root cause, Fix, Lesson**.

Every entry carries a status so the evidence is clear:

- **Fixed and covered**: a code or configuration change, with tests or CI checks that guard it.
- **Fixed, documented**: a change or procedure recorded in the repository, without an automated guard.
- **Known limitation**: understood and written down, but not fixed.

Where the repository records a symptom but not the investigation, the Investigation field says what the documentation supports and no more. Source: [ananthu-sunil/sitepulse](https://github.com/ananthu-sunil/sitepulse), commit `ca5ce69`.

## Index

1. [The shared backend boundary had to be rebuilt](#1-the-shared-backend-boundary-had-to-be-rebuilt)
2. [Integration tests could reach the production database configuration](#2-integration-tests-could-reach-the-production-database-configuration)
3. [Outbound scanning needed SSRF protection](#3-outbound-scanning-needed-ssrf-protection)
4. [The RDS master password rotates, the application URL must not](#4-the-rds-master-password-rotates-the-application-url-must-not)
5. [Connecting to RDS over TLS with the pg driver](#5-connecting-to-rds-over-tls-with-the-pg-driver)
6. [Migration ordering and an immutable Job under Helm and Argo CD](#6-migration-ordering-and-an-immutable-job-under-helm-and-argo-cd)
7. [Terraform destroy failed on RDS deletion protection](#7-terraform-destroy-failed-on-rds-deletion-protection)
8. [Kind cluster creation failed on Docker Desktop](#8-kind-cluster-creation-failed-on-docker-desktop)
9. [Grafana start-up was slow](#9-grafana-start-up-was-slow)
10. [Terraform state started on one machine](#10-terraform-state-started-on-one-machine)
11. [Local and production PostgreSQL versions drifted](#11-local-and-production-postgresql-versions-drifted)
12. [Server and worker exit when PostgreSQL drops connections](#12-server-and-worker-exit-when-postgresql-drops-connections)
13. [The metrics endpoint must not be public](#13-the-metrics-endpoint-must-not-be-public)

[Known limitations and unverified areas](#known-limitations-and-unverified-areas)

---

## 1. The shared backend boundary had to be rebuilt

**Status:** Fixed and covered.

**Problem.** The scan worker was about to be added, and it needed the repositories, scanner and migration runner that lived inside the server workspace.

**Investigation.** The commit history shows a sequence of refactors: moving files from `server/src` into `backend/`, then correcting the layout (`backend/src`), import paths, `tsconfig` settings and a `migrationsDirectory` path. A build script was added during the process and later disappeared as the package matured.

**Root cause.** The shared code was placed in the server workspace before there was a second consumer, so the process boundary and the code boundary did not match.

**Fix.** A real package, `@sitepulse/backend`, consumed by `server` and `worker` through npm workspaces. Builds run backend first, and every Dockerfile copies the workspace manifests so `npm ci` is cached.

**Lesson.** A second consumer exposes a wrong boundary quickly, and the fix is cheaper when tests and the build verify the package edge. CI builds the backend explicitly before type checking because the other workspaces import its output.

## 2. Integration tests could reach the production database configuration

**Status:** Fixed and covered.

**Problem.** Server integration tests ran through the same database configuration as the application, so a test run depended on the production `DATABASE_URL` and could modify real data.

**Investigation.** Commits `fix(server): isolate integration tests from production database` and `separate production database configuration from test database configuration` show the changes: the test cleanup also hit foreign-key violations because scans reference targets.

**Root cause.** The Express app created its own pool from global configuration, and the backend configuration schema required a test URL for every process.

**Fix.** The app is now a factory that receives its pool (`createApp(pool)`). Tests construct it with a pool from `DATABASE_TEST_URL`, which only the test helpers read. The production schema no longer mentions the test URL, and tests clear `scans` before `monitored_targets`.

**Lesson.** Dependency injection at the process edge is the simplest isolation tool. Production processes should not need to know that tests exist.

## 3. Outbound scanning needed SSRF protection

**Status:** Fixed and covered.

**Problem.** The worker requests URLs that users supply. A user could register an internal address, a name that resolves to one, or a public URL that redirects to one.

**Investigation.** The security work was done across several pull requests: validation of the URL, then DNS-aware checks, then handling of redirects, then a unified implementation with duplicated validation removed. The test suite includes a local TLS fixture to exercise the connector.

**Root cause.** Checking a URL string is not enough. DNS can return different addresses over time, one name can return several, and redirects change the target after the first check.

**Fix.** Every request, including each of up to five redirect hops, resolves the host, rejects any unsafe address, and connects to the validated IP while keeping the original hostname for TLS. Unsafe ranges include private, loopback, link-local, carrier-grade NAT, benchmarking, documentation, multicast, unspecified and IPv4-mapped IPv6.

**Lesson.** Validate the thing you connect to and not the thing you were given. Failing closed (`unsafe_target` is recorded as a scan error) keeps rejected scans visible in the history.

## 4. The RDS master password rotates, the application URL must not

**Status:** Fixed, documented.

**Problem.** The database URL the application reads is a fixed string, but the RDS-managed master password rotates every seven days. A URL containing the master password would stop working after the next rotation.

**Investigation.** The Terraform README addresses this before the first deployment: it traces how the credentials differ in creation, rotation and use.

**Root cause.** Two credentials with different lifecycles were being treated as one.

**Fix.** A dedicated application database user with its own stable password, owning the application database so it can run migrations but nothing else. The password is generated locally, piped to `psql` over stdin through an SSM port-forwarding tunnel, and stored in the SecureString parameter without appearing on a command line. The master credential never reaches Terraform, GitHub or the application.

**Lesson.** Identify the lifecycle of every credential before wiring it. Rotation on one side is a silent outage on the other.

**Verification note.** The repository records that the user-creation SQL and migrations ran against a stock PostgreSQL 17.12 container with a non-superuser owner, and the URL-building command ran against a fake `aws`. Its README says the tunnel, the RDS `rds_superuser` master and the end-to-end procedure against real RDS were not verified at the time it was written.

Later evidence resolves part of this. In the automated deployments of December 2026, the host script read the parameter, ran the migrations against the real RDS instance and passed the readiness check (`SELECT 1`), so an application database credential did work in practice. Still not evidenced: the tunnel session itself, which is not logged anywhere I inspected, and whether the seven-day master-password rotation ever occurred while the application was running. The environment ran for about nine days, so that was not observed.

## 5. Connecting to RDS over TLS with the pg driver

**Status:** Fixed, documented, with a known gap.

**Problem.** RDS for PostgreSQL 15 and later requires TLS. The Node `pg` driver version in the repository treats `sslmode=require` as full certificate verification.

**Investigation.** Documented reasoning in the Terraform README: Node does not trust the RDS certificate authority by default, so plain `sslmode=require` would be rejected.

**Root cause.** A difference between libpq's meaning of `require` (encrypt, do not verify) and this driver's.

**Fix.** The URL uses `sslmode=require&uselibpqcompat=true`, which gives standard behavior: encrypted connection, no certificate verification.

**Lesson.** Connection-string options carry security semantics that vary by client library.

**Known limitation.** The server certificate is not verified, so the connection is encrypted but not authenticated. The better follow-up, shipping the RDS CA bundle in the images and using `verify-full`, is documented and not done. The real deployments connected to RDS successfully (migrations ran and readiness passed), so the connection worked. The deployment logs do not show which options the stored URL contained, so I cannot confirm from evidence that it used exactly the settings above.

## 6. Migration ordering and an immutable Job under Helm and Argo CD

**Status:** Fixed and verified on Kind.

**Problem.** The app must start in an exact order: PostgreSQL, then migrations, then server and worker, then client. Helm creates everything at once, and a Job cannot be modified after creation.

**Investigation.** The chart README works through the options. A Helm `pre-install` hook runs before PostgreSQL exists. A `post-install` hook runs after the app has been created. Under Argo CD, `helm template` always renders revision 1, so a Job named after the revision never changes name, and a changed image fails with `field is immutable`.

**Root cause.** Neither Helm hooks nor creation order express "after the database, before the app", and Argo CD does not use Helm releases.

**Fix.** Two layers. Init containers wait for PostgreSQL, for migrations (a read-only script that polls `schema_migrations`) and for the server, so the chart works anywhere. Under Argo CD, the Job is a Sync hook in wave 1 with `BeforeHookCreation`, so it is recreated every sync, and PostgreSQL, the PVC, the server and the client are in other waves. The PVC shares the PostgreSQL wave because Kind binds volumes only on first use.

**Verification.** Recorded in the repository: a throwaway 20-second migration kept new Pods in `Init:0/1` while old Pods served, and a failing migration stopped the sync with the old release still ready.

**Lesson.** Ordering belongs in the platform and not in the operator's head, and in two places when the tool might change.

## 7. Terraform destroy failed on RDS deletion protection

**Status:** Fixed, documented.

**Problem.** During an earlier shutdown attempt, `terraform destroy` stopped with an error that a protected DB instance cannot be deleted. A second error followed: `Too many command line arguments`.

**Investigation.** The runbook records both from the earlier attempt. The plan showed `deletion_protection = true`. For the second error, the author reproduced that Windows PowerShell 5.1 splits an unquoted argument such as `-out=shutdown.tfplan` at the dot, so Terraform received `.tfplan` as an extra argument.

**Root cause.** Two separate causes. Setting `db_deletion_protection = false` in the variables changes only Terraform's desired state, and a destroy calls the delete API against the instance as it currently is. The second cause is shell quoting.

**Fix.** Disable protection on the live instance first (`aws rds modify-db-instance --no-deletion-protection --apply-immediately`), wait for `available`, verify, then plan the destroy to a file and review it. Quote such arguments (`"-out=shutdown.tfplan"`). The runbook also covers stale plans, a half-finished destroy and why `terraform state rm` is never used to get past an error.

**Lesson.** A destroy needs a procedure as careful as the apply: back up the state outside the repository (the runbook notes PowerShell 5.1 writes redirected output as UTF-16, which corrupts a state file, so it copies the object with `aws s3 cp`), verify the backend is S3 (a local backend would read empty state and destroy nothing), and list leftover billable resources afterwards.

**Verification note.** The runbook labels the exact error text and the live RDS values as historical, taken from the earlier attempt, and not re-verifiable from the repository.

## 8. Kind cluster creation failed on Docker Desktop

**Status:** Fixed, documented with numbers.

**Problem.** `kind create cluster` often failed with `could not bootstrap the admin user ... context deadline exceeded`.

**Investigation.** The Kubernetes README records the counts: 5 of 7 attempts failed with the defaults (all 3 with kind's default node image and 2 of 4 with `v1.36.4`).

**Root cause.** The API server answered too slowly on that machine for kubeadm's default one-minute API-call limit.

**Fix.** `kind-config.yaml` raises `kubernetesAPICall` and `controlPlaneComponentHealthCheck` to 4 minutes and pins the node image by digest. With the change, 4 of 4 attempts succeeded.

**Lesson.** Record how often something fails and not only that it failed. The sample is small, and the documentation says so.

## 9. Grafana start-up was slow

**Status:** Fixed, documented.

**Problem.** Grafana took very long to become ready. Two separate effects are recorded.

**Investigation.** First, the image tried to download 21 default plugins from grafana.com at start-up, and those requests timed out inside the cluster. Second, the Docker-based test run recorded a first start of 11.5 minutes (database migrations) against 20 seconds for a restart.

**Root cause.** Default plugin pre-installation needs internet access that the cluster does not use, and the first start on an empty volume is genuinely slow.

**Fix.** `GF_PLUGINS_PREINSTALL_DISABLED=true`, since only the built-in Prometheus datasource is used. A start-up probe with a high failure threshold (120 checks, 10 seconds apart) covers the slow first start without making the liveness probe lenient forever.

**Lesson.** Separate "still starting" from "unhealthy" with a start-up probe, and remove runtime downloads from a workload that should work offline.

## 10. Terraform state started on one machine

**Status:** Fixed, documented. The migration steps were prepared in the repository.

**Problem.** Terraform state for a live stack was a local file. Losing the machine meant losing the record of the infrastructure.

**Investigation.** The repository added a bootstrap root and a migration runbook, with permissions, backups, checks and a recovery section.

**Root cause.** Remote state has a bootstrapping problem: the bucket that stores state cannot be created by the configuration whose state it stores.

**Fix.** A separate `state-bootstrap` root with deliberately local state creates one hardened bucket (versioning, encryption, public access blocked, TLS-only policy, `prevent_destroy`). The main root declares an empty S3 backend, with settings supplied by a git-ignored file and native S3 locking.

**Lesson.** The state bucket outlives everything else, including shutdown. Later documentation treats deleting it as forbidden, and CI keeps `-backend=false` so pull requests never reach it.

## 11. Local and production PostgreSQL versions drifted

**Status:** Known limitation, documented, guarded by CI.

**Problem.** Local development used PostgreSQL 18.4 while RDS ran 17, and a feature could pass locally and fail in production.

**Investigation.** Switching the local Compose image to 17 would not start, because a 17 server cannot open a data directory that 18 initialized.

**Root cause.** PostgreSQL does not support opening a newer major version's data directory with an older server.

**Fix.** CI tests against `postgres:17.12` to match production, and the Kubernetes path uses 17. Local Compose stays on 18.4 and the repository explains why, and that a change needs a fresh volume made deliberately.

**Lesson.** Pick the environment you must not break, which is production, and make CI match it.

## 12. Server and worker exit when PostgreSQL drops connections

**Status:** Known limitation.

**Problem.** When PostgreSQL closes idle connections, for example on restart, the Node process exits with an unhandled `error` event from the pool.

**Investigation.** The Kubernetes README records the exact symptom (`terminating connection due to administrator command`).

**Root cause.** The application's `pg` pool has no `error` event handler.

**Fix.** Not changed. Kubernetes restarts the container and it reconnects. Production relies on `restart: unless-stopped` in the same way.

**Lesson.** A restart policy can hide a missing error handler. The right fix is a handler on the pool, and I treat this as open work.

## 13. The metrics endpoint must not be public

**Status:** Fixed and covered.

**Problem.** Adding `/metrics` to the API created an unauthenticated endpoint describing internals, reachable through the public Nginx proxy that forwards `/api/*`.

**Investigation.** Express matches routes case-insensitively and tolerates a trailing slash, and Nginx normalizes percent-encoding, repeated slashes and `../` before matching, so a naive exact-match block can be bypassed.

**Root cause.** Reverse-proxy path matching and application path matching have different rules.

**Fix.** A case-insensitive regex location in `nginx.conf` returns 404 for `/api/metrics`. A CI script builds the real images on a private network and checks eleven spellings (including `/METRICS`, `/metrics/`, `//metrics`, `%6detrics` and `../`) while confirming that legitimate routes still work. The worker's port is never published.

**Lesson.** Test an access control with adversarial inputs against the real artifacts, not by reading the config.

---

## Known limitations and unverified areas

Collected in one place so claims can be checked.

**Resolved by later evidence**

| Area | Resolution |
|---|---|
| End-to-end run of the automated AWS deployment (OIDC role, SSM document, deploy job) | `docs/automated-deployment.md` says it had not run when written. The GitHub Actions history shows the `deploy` job succeeded in 13 runs, from 12 to 20 December 2026, including release `ca5ce69` with SSM status `Success`, exit code 0 and a passed readiness check. |
| Real-instance test of the deployment scripts | Same runs. The scripts ran on the real instance against real SSM, Parameter Store and ECR. The reboot path is still not evidenced. |

**Still unverified**

| Area | Status |
|---|---|
| Slack delivery to a real workspace | Not verified. Alertmanager was tested with a local stand-in HTTP receiver. |
| Alertmanager and Grafana under Argo CD in a cluster | Not verified. Tested with Docker. Prometheus and kube-state-metrics were tested under Argo CD. |
| Browser check of the deployed dashboard on AWS | Done, but it rests on my account. No screenshot or log exists. The on-host readiness check is the only logged health evidence. |
| Terraform apply and the AWS shutdown | Neither is visible in GitHub. The deployments show the infrastructure existed. The shutdown rests on my account, and no record of the runbook's post-shutdown checks is kept here. |
| CloudWatch logs, alarms and dashboard at run time | Implemented and tested offline. No observation from the running environment was inspected. |
| Reboot recovery of the database secret file (`sitepulse-database-secret.service`) | Tested only with fake binaries in CI. No real reboot is evidenced. |
| Adopting a plain-manifest deployment into Argo CD | Documented procedure, not run. |
| Argo CD tracking `main` | Tested against branches. |

**Design limitations**

- The AWS deployment serves HTTP only on port 8080, with no authentication, restricted by source address.
- Single EC2 host and Single-AZ RDS. There is no automatic rollback.
- RDS server certificates are not verified ([challenge 5](#5-connecting-to-rds-over-tls-with-the-pg-driver)).
- `main` was not branch-protected, so a push deploys.
- The worker cannot scan non-standard ports on AWS because of egress rules.
- The scan history has no retention policy.
- Docker Scout findings for base images and transitive dependencies are recorded as pending a hardening effort. The client's Nginx image runs as the image default user.
- Prometheus targets are static, and no CPU or memory metrics are collected.
- The ECR repositories and the publishing role are not in Terraform.

**Places where the repository's documents disagree with its implementation**

I did not change any of these (documentation-only task) and I treated the implementation as the source of truth.

| Document | Statement | Implementation |
|---|---|---|
| Root README, "In Progress / Future" | Lists dashboards, alerting, CI/CD automation and production deployment as not done | All exist in the repository |
| Root README, "Security Considerations" | Says running as non-root is a future hardening item | The server and worker Dockerfiles end with `USER sitepulse` |
| `docs/automated-deployment.md` | Says the `deploy` job has never run and nothing was applied | Point-in-time statement, now superseded: the `deploy` job succeeded in 13 runs between 12 and 20 December 2026 |
| `infra/terraform/README.md` | Opens by saying Terraform does not deploy the application and that the next milestone is deployment | Later sections and `github-deploy.tf` cover deployment automation |
| `docs/automated-deployment.md` | Says Terraform has 15 tests | `infrastructure.tftest.hcl` contains 28 `run` blocks |
| `docs/adr`, `docs/api`, `docs/diagrams`, `nginx/` | Empty placeholders | No content |
