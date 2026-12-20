# SitePulse AWS Deployment

How SitePulse was provisioned and deployed on AWS, from Terraform to a running application. This is the **AWS deployment path only**. It uses Docker Compose on EC2 and is not managed by Argo CD. The Kubernetes path is in [KUBERNETES-GITOPS.md](KUBERNETES-GITOPS.md).

Sources: [`infra/terraform`](https://github.com/ananthu-sunil/sitepulse/tree/main/infra/terraform), [`infra/state-bootstrap`](https://github.com/ananthu-sunil/sitepulse/tree/main/infra/state-bootstrap), [`.github/workflows/ecr-publish.yml`](https://github.com/ananthu-sunil/sitepulse/blob/main/.github/workflows/ecr-publish.yml), [`scripts`](https://github.com/ananthu-sunil/sitepulse/tree/main/scripts), [`docs/automated-deployment.md`](https://github.com/ananthu-sunil/sitepulse/blob/main/docs/automated-deployment.md), [`docs/ec2-bootstrap.md`](https://github.com/ananthu-sunil/sitepulse/blob/main/docs/ec2-bootstrap.md). Commit `ca5ce69`.

> **Lifecycle.** The AWS infrastructure was used to deploy and verify SitePulse. The infrastructure was subsequently shut down to avoid ongoing costs. Terraform configuration and deployment documentation are retained to support future recreation.
>
> Nothing in this document describes a running environment. The deployed endpoint is no longer active, and the dashboard is not accessible. Account IDs, instance IDs, IP addresses, the database endpoint and all credentials are deliberately omitted.

## Verification record

The deployment was run on real AWS resources. The evidence for each stage differs, so the stages are listed separately. Evidence comes from the GitHub Actions history of `ecr-publish.yml` (inspected 20 December 2026) and from my own account where GitHub has no record.

| Stage | Status | Evidence |
|---|---|---|
| Infrastructure provisioning | Verified manually | Terraform was applied by hand, and GitHub has no record of the apply. The deploy jobs from 12 December 2026 onward reached the Terraform-created instance through the Terraform-created deployment role and SSM document, which shows those resources existed. |
| Image publishing | Verified in CI | The `publish` job pushed SHA-tagged `server`, `worker` and `client` images to ECR on every successful run on `main` (at least 17). The last was `ca5ce69` on 20 December 2026. |
| Automated deployment | Verified in CI | The `deploy` job succeeded in 13 runs, first on 12 December 2026 and last for `ca5ce69` on 20 December 2026. In that run the job log shows the OIDC role assumed, one SSM command sent, and the SSM status `Success` with exit code 0. The whole deployment took 44 seconds. |
| Application startup | Verified in CI | The same log shows the host script pulling the images, running the database migration against RDS, starting the containers, and `passed the readiness check` for `GET /api/ready` through Nginx on port 8080 on the instance. |
| Browser dashboard check | Verified manually | I opened the deployed dashboard for release `ca5ce69` in a browser on port 8080. No screenshot or log of this exists, so it rests on my account. |

Limits of this evidence:

- The readiness check runs on the instance itself. It shows the stack was healthy from the inside. Only the browser check shows the dashboard was reachable from outside, and that check is not independently recorded.
- Neither the Terraform apply nor the later shutdown appears in GitHub.
- No evidence was inspected for CloudWatch log delivery, alarms or the dashboard, so those remain implemented but not runtime-verified.
- The log does not show the options in the database URL (`sslmode`, `uselibpqcompat`). The application did connect to RDS, because migrations ran and readiness passed. Certificate verification is still not enabled ([section 5](#5-rds-postgresql)).

Argo CD played no part in any of this. AWS deployments are driven only by GitHub Actions and SSM.

## Contents

0. [Verification record](#verification-record)
1. [What is created, and by what](#1-what-is-created-and-by-what)
2. [Terraform structure and state](#2-terraform-structure-and-state)
3. [VPC and networking](#3-vpc-and-networking)
4. [EC2 application host](#4-ec2-application-host)
5. [RDS PostgreSQL](#5-rds-postgresql)
6. [ECR, IAM and secrets](#6-ecr-iam-and-secrets)
7. [Deployment automation](#7-deployment-automation)
8. [Production Docker Compose deployment](#8-production-docker-compose-deployment)
9. [Health verification](#9-health-verification)
10. [CloudWatch logs and alarms](#10-cloudwatch-logs-and-alarms)
11. [Deployment sequence, start to finish](#11-deployment-sequence-start-to-finish)
12. [Lifecycle, shutdown and recreation](#12-lifecycle-shutdown-and-recreation)

---

## 1. What is created, and by what

Not everything is in Terraform. Knowing the boundary is part of understanding the design.

| Resource | Managed by |
|---|---|
| VPC, subnets, route tables, Internet Gateway, security groups | Terraform (`network.tf`, `security-groups.tf`) |
| EC2 instance, instance role and profile | Terraform (`ec2.tf`, `iam.tf`) |
| RDS subnet group and PostgreSQL instance | Terraform (`rds.tf`) |
| GitHub deployment role and the SSM command document | Terraform (`github-deploy.tf`) |
| CloudWatch log groups, alarms, dashboard, SNS topic | Terraform (`observability.tf`) |
| Terraform state bucket | Separate Terraform root, `infra/state-bootstrap` |
| ECR repositories (`sitepulse/server`, `worker`, `client`) | Outside Terraform. Created before it and not defined in this repository |
| GitHub OIDC identity provider in the account | Account-wide. Terraform only reads it |
| IAM role that pushes images to ECR (GitHub secret `AWS_ROLE_ARN`) | Outside Terraform and outside this repository |
| SSM SecureString parameter holding the database URL | Created by hand, so the password never enters Terraform state |
| Application database user | Created by hand through an SSM port-forwarding session |

Gap worth stating: the ECR repositories and the publishing role are not defined as code in the repository. A full recreation needs those recreated by hand first. The shutdown runbook lists them as expected survivors for that reason.

## 2. Terraform structure and state

Two independent Terraform roots.

| Root | Purpose | State |
|---|---|---|
| [`infra/state-bootstrap`](https://github.com/ananthu-sunil/sitepulse/tree/main/infra/state-bootstrap) | One S3 bucket for Terraform state: versioning, SSE-S3, Block Public Access, `BucketOwnerEnforced`, a bucket policy denying non-TLS access, `prevent_destroy`, `force_destroy = false` | Local, on purpose. A bucket cannot store the state that creates it |
| [`infra/terraform`](https://github.com/ananthu-sunil/sitepulse/tree/main/infra/terraform) | The application infrastructure | S3 backend with `encrypt = true` and `use_lockfile = true` (native S3 locking, no DynamoDB table) |

The backend settings (bucket, key, region) are not in Git. `versions.tf` declares an empty `backend "s3" {}` and a git-ignored `backend.hcl` supplies the values at `terraform init`. `.terraform.lock.hcl` is committed to pin the AWS provider.

The state was originally local and was moved to S3 by a one-time, documented procedure ([`STATE-MIGRATION.md`](https://github.com/ananthu-sunil/sitepulse/blob/main/infra/terraform/STATE-MIGRATION.md)) with a backup, checks before and after, and a rule never to run `init -migrate-state` elsewhere.

Verified commands from the repository:

```bash
cd infra/terraform
terraform init -backend-config=backend.hcl        # state already in S3
terraform fmt -check -recursive
terraform validate
terraform test                                     # offline, mocked provider
terraform plan -out tfplan
terraform apply tfplan
```

`terraform init -backend=false` is enough for `fmt`, `validate` and `test`, and it is what CI uses. [`terraform-ci.yml`](https://github.com/ananthu-sunil/sitepulse/blob/main/.github/workflows/terraform-ci.yml) has no AWS credentials, never runs `plan` or `apply`, and checks both roots on every relevant pull request. Applying is always a manual step.

Required inputs with no default: `aws_region` and `github_oidc_subject_prefix`. `allowed_app_cidrs` defaults to an empty list, which means nobody can reach the application until an address is added. The region is a deliberate input so that nothing assumes one.

## 3. VPC and networking

Defined in `network.tf` and `security-groups.tf`. The diagram in [ARCHITECTURE.md](ARCHITECTURE.md#3-aws-production-architecture) shows the layout.

- One VPC, with a configurable CIDR (default `10.20.0.0/16`).
- One **public** subnet. Its route table sends `0.0.0.0/0` to the Internet Gateway.
- Two **private** subnets in different Availability Zones. RDS requires subnets in at least two AZs. Their route table has no routes beyond the VPC.
- **No NAT Gateway, no VPC endpoints, no Elastic IP.** The EC2 instance has an auto-assigned public IPv4 address. It reaches ECR, SSM and monitored sites directly. A NAT Gateway is needed only for instances without a public IP, and it would add a monthly cost comparable to the instance itself.

Security groups:

| Group | Inbound | Outbound |
|---|---|---|
| `app` | TCP 8080 from each address in `allowed_app_cidrs` | TCP 443 and 80 to anywhere (AWS APIs and monitored sites), TCP 5432 to the `database` group |
| `database` | TCP 5432 from the `app` group only | none defined |

There is no SSH rule and no key pair. Operators connect with Session Manager. A limitation the repository documents: the egress rules mean the worker cannot scan sites on ports other than 80 and 443.

## 4. EC2 application host

`ec2.tf` creates one `t3.small` Amazon Linux 2023 instance in the public subnet.

- x86_64 is enforced by a Terraform precondition, because CI publishes x86_64 images. A Graviton type fails at plan time.
- The root volume is encrypted gp3.
- IMDSv2 is required with a hop limit of 1, so containers cannot reach the instance role credentials.
- `lifecycle { ignore_changes = [ami] }` stops a newer AMI from replacing the instance on the next plan.

The instance starts empty. [`scripts/bootstrap-ec2.sh`](https://github.com/ananthu-sunil/sitepulse/blob/main/scripts/bootstrap-ec2.sh) prepares it, and it is idempotent. It installs Docker, the AWS CLI and `flock` if missing, installs the Docker Compose plugin (version-pinned, SHA-256 verified), writes Docker log rotation settings, and installs `compose.prod.yml`, the deploy and restore scripts and a systemd unit under `/opt/sitepulse`. The files come over HTTPS from the public GitHub repository at an exact 40-character commit SHA, so what was reviewed is what is installed. A branch or tag name is rejected. The bootstrap is run through SSM Run Command, with no SSH.

## 5. RDS PostgreSQL

`rds.tf`: engine `postgres` version 17, class `db.t4g.micro`, 20 GB gp3, encrypted, `publicly_accessible = false`, Single-AZ, 7-day automated backups, minor upgrades automatic.

Master credentials are managed by RDS in Secrets Manager (`manage_master_user_password = true`), so no password exists in Terraform configuration, variables, outputs or state. That password **rotates every seven days**, so the application must not use it. This led to a procedure documented in the repository:

1. Open an SSM port-forwarding session through the EC2 instance to the private RDS endpoint.
2. Using the master credentials read from Secrets Manager into shell variables, create a dedicated login role, make it the owner of the application database, and generate its password locally with `openssl rand`.
3. Store the full connection URL in an SSM SecureString parameter, built so the password travels only through stdin and environment variables, never a command line.

The application owns its database, so it can run its own migrations, and has no rights outside it. The URL uses `sslmode=require&uselibpqcompat=true`. RDS for PostgreSQL 15 and later requires TLS, and the `pg` driver treats plain `sslmode=require` as full certificate verification, which fails because Node does not trust the RDS certificate authority by default. `uselibpqcompat=true` gives standard `require` behavior: **the connection is encrypted but the server certificate is not verified.** Shipping the RDS CA bundle in the images and using `verify-full` is documented as the better follow-up and was not done.

Version note: production and CI use PostgreSQL 17. The local Compose file stays on 18.4 because a 17 server cannot open a data directory created by 18.

## 6. ECR, IAM and secrets

### Amazon ECR

Three repositories, one per image. Images are tagged with the full commit SHA, and also `latest` on `main`. **Deployments use only the SHA.** `latest` is never deployed, so a deployment is always reproducible and reversible.

### IAM roles

| Role | Created by | Assumed by | Can do |
|---|---|---|---|
| EC2 instance role | Terraform | The EC2 instance | `AmazonSSMManagedInstanceCore`, `AmazonEC2ContainerRegistryReadOnly`, `ssm:GetParameter` on **one** parameter, `logs:CreateLogStream` and `logs:PutLogEvents` on the four SitePulse log groups |
| ECR publishing role | Outside Terraform | GitHub Actions via OIDC | Push images to the three repositories. Not defined in this repository |
| GitHub deployment role | Terraform | GitHub Actions via OIDC, `main` branch only | `ssm:SendCommand` for one document on one instance, and `ssm:GetCommandInvocation` |

The deployment role's trust policy checks the OIDC audience (`sts.amazonaws.com`) and an exact subject string for the `main` branch, with no wildcards. The repository uses GitHub's immutable subject format, which includes numeric owner and repository IDs, so a deleted and recreated repository with the same name cannot inherit access. Credentials last at most an hour.

`ssm:GetCommandInvocation` is the only action granted on `*`, because AWS offers no resource-level permission for it. The repository lists this under limitations.

### The secret path

```text
SSM Parameter Store SecureString (KMS-encrypted)
   -> read by the host script with the instance role
   -> shell variable only
   -> /run/sitepulse/database-url   (tmpfs, directory 0700, file 0400, owned by the image user)
   -> Compose file secret, read-only bind mount
   -> /run/secrets/database_url inside the containers  (DATABASE_URL_FILE)
```

The reasoning: environment variables are stored in container metadata and readable by `docker inspect`. A file mount keeps the value out of it. The deploy script checks that `/run` is tmpfs and refuses to write the credential to disk, and it fails a deployment if `DATABASE_URL` is found in any container environment. The file is replaced atomically with `rename(2)`, so a restarting container always finds a complete file. A systemd unit, `sitepulse-database-secret.service`, recreates the file from SSM after a reboot, before Docker starts.

The repository states the limit of this design: a Compose file secret is not encrypted storage. It does not protect against root on the host or anyone with Docker daemon access, and a rotated password reaches running containers only after the next deployment.

## 7. Deployment automation

`ecr-publish.yml` runs on a push to `main` or a manual dispatch, with three jobs:

| Job | AWS access | What it does |
|---|---|---|
| `validate` | None. No `id-token` permission | `npm ci`, backend build, type check, full test suite against `postgres:17.12`, production builds, three Docker image builds |
| `publish` | OIDC, publishing role | Needs `validate` and `github.ref == refs/heads/main`. Builds with Buildx and the GitHub Actions cache, pushes `server`, `worker` and `client` tagged with the long SHA and `latest` |
| `deploy` | OIDC, deployment role | Needs `publish` and `main`. Checks required repository variables, assumes the deployment role, runs `scripts/ci/ssm-deploy.sh` |

A manual run from another branch can validate but cannot publish or deploy. The `deploy` job has a concurrency group so only one deployment runs at a time. A new one waits and never cancels a running one.

`ssm-deploy.sh` sends the SSM document `sitepulse-production-deploy` and polls to a final status. Input from the remote host is untrusted, so the output is wrapped in GitHub's `stop-commands` markers to prevent injected workflow commands. The script tolerates a short "command not found yet" window, stops at once on permission errors, gives up after 25 minutes, and does **not** cancel the remote deployment on a timeout, because stopping a migration halfway is more dangerous than letting it finish.

The SSM document is the control point. It runs one command, `deploy-production.sh <sha> <region> <registry>`, and each parameter must match a strict pattern (a 40-character lowercase hex SHA, a region name, an ECR registry hostname) before anything executes. The role therefore cannot run arbitrary commands as root.

Repository variables (non-secret): `AWS_REGION`, `AWS_DEPLOY_ROLE_ARN`, `SITEPULSE_INSTANCE_ID`, optionally `SITEPULSE_DEPLOY_DOCUMENT`. The ECR publishing role ARN is the secret `AWS_ROLE_ARN`. `terraform output github_actions_variables` prints the values.

Documented limitations: `main` was not branch-protected, so a push to `main` deploys; there is no automatic rollback; SSM output is limited to the last 24,000 characters; and replacing the instance changes its ARN, so Terraform must be re-applied and the instance ID variable updated.

## 8. Production Docker Compose deployment

On the host, [`deploy-production.sh`](https://github.com/ananthu-sunil/sitepulse/blob/main/scripts/deploy-production.sh) runs as root under an exclusive `flock` lock:

1. Validate arguments, required commands and the Compose file. Nothing changes yet.
2. Check that `/run/sitepulse` is tmpfs.
3. Read the database URL from Parameter Store into a shell variable.
4. Log in to ECR and pull the three images by SHA. Confirm they run as the same non-root user.
5. Stage the secret as a **candidate** file. The existing secret is untouched.
6. Run migrations **using the candidate**. This proves the credential works before it replaces the file running containers rely on. If this fails, the candidate is deleted and the running application is unchanged.
7. Atomically rename the candidate over the live secret file.
8. Start `server`, `worker` and `client` (recreating them if the secret changed).
9. Verify the containers are running, none has `DATABASE_URL` in its environment, and `GET /api/ready` succeeds through Nginx on port 8080.

Steps 1 to 7 do not modify running containers. If step 8 or 9 fails, the script reports that the failure happened after rollout began and prints container status and redacted logs. It never deletes volumes or data.

To roll back, deploy the previous known-good SHA after checking that its code works with the current schema, because migrations are not undone.

The deployment scripts are tested without AWS. The test harness runs them in a throwaway Debian container against fake `aws`, `docker` and `curl` binaries, including a case where `/run` is not tmpfs. The repository says these tests do not replace a test on a real instance. That has since been done for deployments: the script ran on the real instance in 13 successful automated deployments, with real SSM, Parameter Store and ECR (see the [verification record](#verification-record)). What no evidence covers is the reboot path, where `sitepulse-database-secret.service` rebuilds the secret file before Docker starts.

## 9. Health verification

Three layers, from the inside out:

1. The Compose healthcheck on the server calls `/ready` every 15 seconds, so the client container starts only after the server is healthy.
2. The deploy script calls `/api/ready` through Nginx on port 8080. This exercises the real path: Nginx, the proxy rule, the server and the database.
3. After a deployment, the operator checks from an allowed address:

```powershell
$ip = terraform output -raw ec2_public_ip
Invoke-RestMethod "http://${ip}:8080/api/health"      # status: ok
Invoke-RestMethod "http://${ip}:8080/api/ready"       # status: ready (database reachable)
```

If these time out, the caller's address is missing from `allowed_app_cidrs`.

**What was actually observed.** Layer 2 passed in the logged deployment of `ca5ce69`. Layer 3 as written (the two `Invoke-RestMethod` calls) has no record. What I did record is opening the dashboard in a browser on port 8080, which confirms external reachability and that the frontend loaded. It does not separately record the `/api/health` response. Layer 1 is implied by the same run, because the client container starts only after the server is healthy and the deployment went on to pass layer 2. None of this can be repeated now, because the infrastructure is shut down.

## 10. CloudWatch logs and alarms

Defined in `observability.tf`.

- **Logs.** Four groups (`/sitepulse/production/server`, `worker`, `client`, `migration`), 14-day retention. Containers use the Docker `awslogs` driver in non-blocking mode with a 4 MB buffer. Non-blocking prevents a slow CloudWatch from blocking the application, and the trade-off is that logs can be dropped when the buffer fills. Terraform creates the groups, `awslogs-create-group` is `false`, and the instance role can only create streams and put events, so a typo cannot create stray groups.
- **Alarms.** EC2 CPU above 80 % (3 of 3 five-minute periods), EC2 status check failed, RDS CPU above 80 %, RDS free storage below 2 GiB. All notify an SNS topic, which has an email subscription if `alert_email` is set. The subscription must be confirmed or nothing is delivered.
- **Topic policy.** Only `cloudwatch.amazonaws.com` may publish, and only for this account and these alarm names.
- **Dashboard.** `sitepulse-production-overview` shows EC2 and RDS metrics with alarm thresholds.

Runtime status: implemented in Terraform and checked by offline tests. No log, alarm or dashboard observation from the running environment was inspected, so this is not runtime-verified.

Not covered: EC2 memory and disk usage need the CloudWatch Agent, which was not installed. The Prometheus application metrics are not collected on AWS.

## 11. Deployment sequence, start to finish

This is the order the repository's documents prescribe for a new environment. Order matters because several steps depend on resources outside Terraform.

1. **State bucket.** Apply `infra/state-bootstrap` once. Keep its local state backed up.
2. **Account prerequisites.** The GitHub OIDC provider exists. The three ECR repositories and the publishing role exist. Set the GitHub secret `AWS_ROLE_ARN`.
3. **Variables.** Create `terraform.tfvars` and `backend.hcl` from the `.example` files (both git-ignored). Set the region, an allowed CIDR for your own address, the OIDC subject prefix and an alert email.
4. **Terraform.** `terraform init -backend-config=backend.hcl`, then `terraform plan` and read it, then `terraform apply`. Confirm the SNS subscription email.
5. **Bootstrap the host.** Run `bootstrap-ec2.sh` through SSM Run Command at a pushed commit SHA.
6. **Database user and parameter.** Create the application database user and store its URL in the SecureString parameter ([section 5](#5-rds-postgresql)).
7. **GitHub variables.** Set `AWS_DEPLOY_ROLE_ARN` and `SITEPULSE_INSTANCE_ID` from `terraform output`.
8. **Deploy.** Push to `main`, or `gh workflow run ecr-publish.yml --ref main`. The pipeline validates, publishes and deploys.
9. **Verify.** Check the readiness endpoints and that CloudWatch log streams appear.

The repository's own warning applies: merging to `main` starts a real deployment, so steps 4 to 7 must come before the merge. If they do not, images are still published, and the deploy job fails with a message that names the missing variable.

## 12. Lifecycle, shutdown and recreation

**The AWS infrastructure was used to deploy and verify SitePulse. The infrastructure was subsequently shut down to avoid ongoing costs. Terraform configuration and deployment documentation are retained to support future recreation.**

The last release deployed was `ca5ce69` on 20 December 2026. After the shutdown the endpoint on port 8080 is no longer active. The shutdown itself is not visible in GitHub: no later `ecr-publish.yml` run exists, so no deploy job has failed against a terminated instance, and the shutdown rests on my account. This documentation has no record of which runbook steps were carried out, such as the post-shutdown review of leftover resources, so it does not claim they were all completed.

The repository contains a shutdown and reactivation runbook, [`infra/terraform/shutdown-procedure.md`](https://github.com/ananthu-sunil/sitepulse/blob/main/infra/terraform/shutdown-procedure.md). Its design is the useful part:

- **Destroy rather than stop.** A stopped EC2 instance still pays for its volume, and RDS restarts a stopped database after seven days. `terraform destroy` removes about 40 resources: compute, database, network and monitoring.
- **Keep what is cheap and hard to rebuild:** the versioned state bucket, the OIDC provider, the ECR repositories and the publishing role.
- **Data is discarded.** With `db_skip_final_snapshot = true` the database and its automated backups are deleted permanently. The runbook states this in a warning and describes the alternative, a kept final snapshot.
- **Before destroying:** back up the state outside the repository, confirm the backend is S3 (a local backend would read empty state and destroy nothing), disable `ecr-publish.yml` so pushes do not fail a deploy job against a terminated instance, and review a saved destroy plan.
- **RDS deletion protection** must be switched off on the live instance with `aws rds modify-db-instance` before destroy. Changing the Terraform variable alone is not enough ([challenge 7](CHALLENGES-AND-LEARNINGS.md#7-terraform-destroy-failed-on-rds-deletion-protection)).
- **After destroying:** list residual resources (instances, volumes, snapshots, NAT gateways, Elastic IPs, load balancers, log groups, secrets, KMS keys) to confirm nothing keeps billing.

Recreation is `terraform init` and `apply` plus the manual steps in [section 11](#11-deployment-sequence-start-to-finish). The runbook expects roughly 40 resources to be added and lists a verification checklist.
