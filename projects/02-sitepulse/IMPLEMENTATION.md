# SitePulse Implementation

How the application is built. For the infrastructure around it, see [AWS-DEPLOYMENT.md](AWS-DEPLOYMENT.md) and [KUBERNETES-GITOPS.md](KUBERNETES-GITOPS.md). For component relationships, see [ARCHITECTURE.md](ARCHITECTURE.md#2-application-architecture).

Source links point to the `main` branch of [ananthu-sunil/sitepulse](https://github.com/ananthu-sunil/sitepulse). Documentation reflects commit `ca5ce69`.

## Contents

1. [Monorepo structure](#1-monorepo-structure)
2. [Frontend](#2-frontend)
3. [Express API](#3-express-api)
4. [Shared backend package](#4-shared-backend-package)
5. [Data layer](#5-data-layer)
6. [Worker](#6-worker)
7. [How a website is checked](#7-how-a-website-is-checked)
8. [Dockerfiles](#8-dockerfiles)
9. [Docker Compose](#9-docker-compose)
10. [Configuration](#10-configuration)
11. [Health, readiness and metrics endpoints](#11-health-readiness-and-metrics-endpoints)
12. [Migrations and persistence](#12-migrations-and-persistence)
13. [Testing approach](#13-testing-approach)

---

## 1. Monorepo structure

One repository, four npm workspaces declared in the [root `package.json`](https://github.com/ananthu-sunil/sitepulse/blob/main/package.json).

| Workspace | Path | Responsibility |
|---|---|---|
| `@sitepulse/backend` | [`backend/`](https://github.com/ananthu-sunil/sitepulse/tree/main/backend) | Shared library: database access, scanning, health calculation, migrations. Not a process. |
| `server` | [`server/`](https://github.com/ananthu-sunil/sitepulse/tree/main/server) | HTTP API. Routing, validation, responses, metrics. |
| `worker` | [`worker/`](https://github.com/ananthu-sunil/sitepulse/tree/main/worker) | Scheduling and executing scan cycles. |
| `client` | [`client/`](https://github.com/ananthu-sunil/sitepulse/tree/main/client) | React single-page dashboard. |

Other top-level directories: `docker/` (three Dockerfiles, Nginx config, Postgres init script), `infra/` (Terraform, Helm, Argo CD, Kubernetes manifests), `scripts/` (deployment scripts and their tests), `deploy/systemd/` (boot-time secret recovery unit), `docs/` (deployment and bootstrap guides).

The server and worker import the backend package from its compiled `dist` output, so the root scripts build `@sitepulse/backend` first. Root scripts (`typecheck`, `test`, `build`) run each workspace in that order.

The separation exists because the server and worker both need the same database code and scanner. Extracting that into a package, rather than letting one process import the other, kept the two processes independent (see [challenge 1](CHALLENGES-AND-LEARNINGS.md#1-the-shared-backend-boundary-had-to-be-rebuilt)).

## 2. Frontend

[`client/`](https://github.com/ananthu-sunil/sitepulse/tree/main/client) uses React 19, React Router 7 and Vite 8 with TypeScript. It has no state-management or UI library. Source is organized by feature under [`client/src/features`](https://github.com/ananthu-sunil/sitepulse/tree/main/client/src/features):

| Page | Shows |
|---|---|
| Overview | Counts of monitored, operational and down sites, average response time, 24 h uptime, status distribution, recent checks |
| Monitors | Searchable, filterable list with latest response time and trend. Add-monitor dialog, validated in the browser and again by the API |
| Monitor details | Status, HTTP status, uptime, failures in a row, history bars, response-time chart, last 100 checks, pause and resume |
| Incidents, Settings | Current outages, API connectivity, theme. Incident history, deleting monitors and authentication are marked as unavailable because the API does not offer them |

All data comes from the real API through [`client/src/services`](https://github.com/ananthu-sunil/sitepulse/tree/main/client/src/services). The client README states nothing is simulated.

The production build is static files served by Nginx. The Nginx configuration sets a strict Content-Security-Policy (`default-src 'self'`, no inline scripts or styles), `X-Content-Type-Options`, `X-Frame-Options` and `Referrer-Policy`. A test fails the build if any component uses an inline style, and a CI script renders every route in headless Chromium under the real CSP to catch violations.

## 3. Express API

[`server/src/app.ts`](https://github.com/ananthu-sunil/sitepulse/blob/main/server/src/app.ts) builds the Express application from a factory, `createApp(pool)`. The database pool is injected, which let tests run against a dedicated test database without touching the production pool.

| Method and path | Purpose |
|---|---|
| `GET /health` | Liveness. Always `{"status":"ok"}` while the process runs. |
| `GET /ready` | Readiness. Runs `SELECT 1`. Returns 200 `ready` or 503 `not_ready`. |
| `GET /metrics` | Prometheus exposition. Registered before the metrics middleware so scrapes do not count as traffic. |
| `GET /targets` | List targets. |
| `POST /targets` | Create a target. Body `{"url": "..."}`, validated with Zod: a valid URL, `http` or `https` only. |
| `GET /targets/:id` | One target. |
| `PATCH /targets/:id` | Activate or deactivate (`{"active": boolean}`). |
| `GET /targets/:id/scans` | Scan history, newest first. Default limit 50, maximum 100. A larger value is rejected, not clamped. |
| `GET /targets/:id/status` | Health computed from the last 24 hours of scans. |

There is no `DELETE` and no authentication. Configuration is parsed and validated once at startup by [`server/src/config/env.ts`](https://github.com/ananthu-sunil/sitepulse/blob/main/server/src/config/env.ts). [`server/src/server.ts`](https://github.com/ananthu-sunil/sitepulse/blob/main/server/src/server.ts) handles `SIGINT` and `SIGTERM` by closing the HTTP server and then the pool.

## 4. Shared backend package

[`backend/src`](https://github.com/ananthu-sunil/sitepulse/tree/main/backend/src) holds everything that is neither HTTP nor scheduling.

| Directory | Contents |
|---|---|
| `config/` | [`database-url.ts`](https://github.com/ananthu-sunil/sitepulse/blob/main/backend/src/config/database-url.ts): the single function that resolves the connection string for server, worker and migration CLI |
| `db/` | Repositories for targets and scans, scan history queries, the migration runner and its CLI, SQL migration files |
| `health/` | `calculateHealth`: a pure function from scans to status, uptime, average response time and consecutive failures |
| `network/` | SSRF protection: IP classification, DNS resolution, a validated connector and a safe fetch |
| `scanner/` | `scanTarget` (one HTTP check) and `performScan` (load target, check, persist) |

Keeping `calculateHealth` pure made it testable without a database. The repositories are tested against a real PostgreSQL instance.

## 5. Data layer

PostgreSQL through the `pg` driver, with hand-written SQL and no ORM. There are two tables, created by [`001_create_monitoring_tables.sql`](https://github.com/ananthu-sunil/sitepulse/blob/main/backend/src/db/migrations/001_create_monitoring_tables.sql):

- `monitored_targets`: `id`, unique `url`, `active`, `created_at`, `updated_at`.
- `scans`: `id`, `target_id` (foreign key), `status_code`, `response_time_ms`, `available`, `scanned_at`.

[`002_add_scan_error.sql`](https://github.com/ananthu-sunil/sitepulse/blob/main/backend/src/db/migrations/002_add_scan_error.sql) makes `status_code` nullable and adds an `error` column. A failed scan (timeout, network error, unsafe target) has no HTTP status, and it is still recorded, so downtime is data and not a gap.

The server's pool size, idle timeout and connection timeout are configurable. The worker uses `pg` defaults.

## 6. Worker

[`worker/src/worker.ts`](https://github.com/ananthu-sunil/sitepulse/blob/main/worker/src/worker.ts) wires four things together: configuration, a pool, the metrics runtime and a scheduler.

- **Scheduler** ([`scheduler.ts`](https://github.com/ananthu-sunil/sitepulse/blob/main/worker/src/scheduler.ts)). Runs the first cycle immediately, then schedules the next one only after the previous one finishes. Cycles therefore never overlap, even if a scan is slower than the interval.
- **Scan cycle** ([`scan-cycle.ts`](https://github.com/ananthu-sunil/sitepulse/blob/main/worker/src/scan-cycle.ts)). Lists active targets and scans them one at a time. An exception from one target is logged and counted as a failed scan, and the cycle continues with the next target.
- **Graceful shutdown.** On `SIGINT` or `SIGTERM` it stops scheduling, lets the in-flight cycle finish, stops the heartbeat and metrics server, and closes the pool.
- **Metrics isolation.** If the metrics port cannot be bound, the worker logs the error and keeps scanning. Losing metrics must not stop monitoring.

`SCAN_INTERVAL_MS` is required and must be a positive number. The worker exits at startup otherwise.

## 7. How a website is checked

[`scanner.ts`](https://github.com/ananthu-sunil/sitepulse/blob/main/backend/src/scanner/scanner.ts) performs one `GET` with a 5-second timeout and measures elapsed time. The result is `available` only for a final status in the 2xx range. Failures are classified as `timeout`, `network_error` or `unsafe_target`.

The request goes through [`safe-fetch.ts`](https://github.com/ananthu-sunil/sitepulse/blob/main/backend/src/network/safe-fetch.ts), because the worker fetches URLs that users supply, which is a server-side request forgery risk. For every request, including each redirect hop (up to five):

1. Only `http:` and `https:` are accepted.
2. The hostname is resolved. If any resolved address is unsafe, the scan fails as `unsafe_target`. Unsafe covers private ranges, loopback, link-local (including the cloud metadata address range), carrier-grade NAT, benchmarking, documentation, multicast and unspecified addresses, plus IPv4-mapped IPv6 forms ([`ip-safety.ts`](https://github.com/ananthu-sunil/sitepulse/blob/main/backend/src/network/ip-safety.ts)).
3. The connection is made to the validated IP address, with the original hostname kept for TLS server name and the `Host` header. This stops a DNS answer from changing between validation and connection.

The feature is covered by tests, including redirect and connector tests with a local TLS fixture. Its history is a series of hardening commits (see [challenges](CHALLENGES-AND-LEARNINGS.md#3-outbound-scanning-needed-ssrf-protection)).

## 8. Dockerfiles

Three multi-stage Dockerfiles under [`docker/`](https://github.com/ananthu-sunil/sitepulse/tree/main/docker).

| Image | Build stage | Runtime stage |
|---|---|---|
| `server` | `node:24-alpine`, `npm ci`, build backend then server | `node:24-alpine`, `npm ci --omit=dev`, compiled output only, non-root user `sitepulse`, `CMD node server/dist/server.js` |
| `worker` | same pattern | same pattern, `CMD node worker/dist/worker.js` |
| `client` | `node:24-alpine`, Vite production build | `nginx:alpine` with only the built assets and `nginx.conf` |

Manifests are copied before source so Docker caches the `npm ci` layer. The server image also contains the migration CLI, so the same image runs migrations and serves the API.

Remaining hardening opportunities documented in the repository: known vulnerabilities in base images and transitive dependencies (found with Docker Scout) are tracked for a later effort. The client image's Nginx runs as the image default user.

## 9. Docker Compose

Three files, used together or alone.

| File | Use |
|---|---|
| [`compose.yml`](https://github.com/ananthu-sunil/sitepulse/blob/main/compose.yml) | Local full stack: PostgreSQL, a `migration` service, server, worker, client on host port 8080 |
| [`compose.dev.yml`](https://github.com/ananthu-sunil/sitepulse/blob/main/compose.dev.yml) | Overlay that publishes PostgreSQL on host port 5432 for local development |
| [`compose.prod.yml`](https://github.com/ananthu-sunil/sitepulse/blob/main/compose.prod.yml) | AWS host: no database container, images from ECR by SHA, file-backed secret, CloudWatch logging |

Start-up order in `compose.yml` is enforced with `depends_on` conditions. PostgreSQL must be healthy (`pg_isready`), the migration service must complete successfully, and then the server and worker start. The client waits for the server.

`compose.prod.yml` differs in ways that matter:

- The database URL is a Compose **file secret**, read through `DATABASE_URL_FILE`. There is no `DATABASE_URL` in any container environment.
- Images are `${ECR_REGISTRY}/sitepulse/<name>:${RELEASE_SHA}`. Variables use `:?` so a missing value is an error and not an empty string.
- The `migration` service is in an `ops` profile, so it runs only when the deploy script asks for it.
- Containers log to CloudWatch with the `awslogs` driver in non-blocking mode and a local cache so `docker logs` still works. Docker cannot create log groups, so Terraform must create them first.
- The server has a healthcheck against `/ready`, and `stop_grace_period` is 30 seconds so in-flight work can finish.

## 10. Configuration

Everything is environment-driven. Secrets are never defaults. [`.env.example`](https://github.com/ananthu-sunil/sitepulse/blob/main/.env.example) contains placeholders only.

| Variable | Used by | Meaning |
|---|---|---|
| `DATABASE_URL` | server, worker, migration | Connection string for local development |
| `DATABASE_URL_FILE` | server, worker, migration | Path to a file holding the connection string. **Takes precedence.** A missing or empty file is a startup error with no fallback |
| `DATABASE_TEST_URL` | tests only | Isolated test database. Production processes never read it |
| `PORT` | server | HTTP port, default 3000 |
| `NODE_ENV` | server | `development`, `test` or `production` |
| `DATABASE_POOL_MAX`, `DATABASE_IDLE_TIMEOUT_MS`, `DATABASE_CONNECTION_TIMEOUT_MS` | server | Pool tuning (defaults 10, 10000, 5000) |
| `SCAN_INTERVAL_MS` | worker | Time between scan cycles |
| `WORKER_METRICS_PORT` | worker | Metrics port, default 9464 |
| `POSTGRES_PASSWORD` | local Compose | Password for the local PostgreSQL container |

Error messages from the connection-string resolver name the file path and the error code but never print the file contents or the URL.

## 11. Health, readiness and metrics endpoints

| Endpoint | Meaning | Used by |
|---|---|---|
| `/health` | The process is alive and the event loop responds | Kubernetes liveness probe |
| `/ready` | The process can reach PostgreSQL | Compose healthcheck, Kubernetes readiness probe, the deploy script (through Nginx as `/api/ready`) |
| `/metrics` (server, 3000) | Prometheus metrics | Prometheus on Kubernetes. Blocked at the Nginx edge |
| `/metrics` (worker, 9464) | Prometheus metrics | Prometheus on Kubernetes. Never published |

Separating liveness from readiness matters: a database outage should stop traffic to the server (not ready) without causing Kubernetes to kill and restart a healthy process.

Metric names and meanings are in [OBSERVABILITY.md](OBSERVABILITY.md#1-application-instrumentation).

## 12. Migrations and persistence

[`migrate.ts`](https://github.com/ananthu-sunil/sitepulse/blob/main/backend/src/db/migrate.ts) is a small, explicit runner:

1. Create `schema_migrations` if absent.
2. List `.sql` files in the migrations directory, sorted by name.
3. Skip files already recorded.
4. For each pending file: `BEGIN`, run the SQL, record the filename, `COMMIT`. On error, `ROLLBACK` and fail.

Properties that follow: it is safe to run on every deployment, a failed migration leaves no partial change, and there are no down-migrations. Rolling back application code therefore requires that the older code works with the newer schema.

Migrations are never run by the server on start-up. They run as a separate step in each environment: a Compose service locally, a step in the deploy script on AWS, and an Argo CD Sync hook Job on Kubernetes. In Kubernetes, the server and worker Pods also have an init container that waits until every migration file is recorded.

Persistence:

- **Local Compose:** the named volume `sitepulse-postgres-data`. `docker compose down` keeps it. `down -v` deletes it.
- **AWS:** RDS storage, with automated backups.
- **Kubernetes:** the `postgres-data` PersistentVolumeClaim.

## 13. Testing approach

Database code is tested against a real PostgreSQL instance, not mocks. CI runs `postgres:17.12` to match RDS. Server tests use Supertest through the injected-pool factory. Metrics tests include a strict exposition-format parser to prove the output is valid, and tests assert that metric labels stay bounded (no URLs, IDs or error text).

Beyond application tests, the repository tests its operational code: the deployment scripts run against fake `aws`, `docker` and `curl` binaries in a throwaway container, Terraform has `terraform test` suites using a mocked provider, and alert rules have `promtool` unit tests. See [CI](ARCHITECTURE.md#4-cicd-architecture) for where each runs.
