# SitePulse Observability

How SitePulse is instrumented, and how Prometheus, kube-state-metrics, Grafana and Alertmanager use that instrumentation on the **local Kind cluster**. On AWS, observability is CloudWatch only (logs, four alarms and a dashboard), described in [AWS-DEPLOYMENT.md](AWS-DEPLOYMENT.md#10-cloudwatch-logs-and-alarms). The Prometheus stack is not deployed on AWS.

Sources: [`server/src/metrics`](https://github.com/ananthu-sunil/sitepulse/tree/main/server/src/metrics), [`worker/src/metrics`](https://github.com/ananthu-sunil/sitepulse/tree/main/worker/src/metrics), [`infra/helm/observability`](https://github.com/ananthu-sunil/sitepulse/tree/main/infra/helm/observability). Commit `ca5ce69`.

## Contents

1. [Application instrumentation](#1-application-instrumentation)
2. [Prometheus and kube-state-metrics](#2-prometheus-and-kube-state-metrics)
3. [Grafana](#3-grafana)
4. [Alerting: rules, Alertmanager and Slack](#4-alerting-rules-alertmanager-and-slack)
5. [Monitoring flow](#5-monitoring-flow)
6. [What was tested and what was not](#6-what-was-tested-and-what-was-not)

---

## 1. Application instrumentation

Both the server and the worker use the official Prometheus client for Node.js, `@prometheus-io/client`. Each component keeps its own registry in memory and renders it in the Prometheus text format on `GET /metrics`. Prometheus pulls the endpoint. The application never pushes. Each component has its own registry, rather than the library's global one, so the two do not mix and tests can create many apps without "already registered" errors. Default Node.js process metrics (CPU, memory, event loop lag, garbage collection, uptime) are included.

### Server: `GET /metrics` on port 3000

| Metric | Type | Labels | Meaning |
|---|---|---|---|
| `sitepulse_http_requests_total` | counter | `method`, `route`, `status_code` | Completed requests |
| `sitepulse_http_request_duration_seconds` | histogram | same | Request duration. Buckets from 0.05 s to 5 s |
| `sitepulse_http_requests_in_progress` | gauge | none | Requests currently being handled |

The middleware is in [`server/src/metrics/http-metrics.ts`](https://github.com/ananthu-sunil/sitepulse/blob/main/server/src/metrics/http-metrics.ts). Points worth explaining:

- The `route` label is the route **template** (`/targets/:id/scans`), never the URL, and unmatched requests are labeled `unmatched`.
- A client that disconnects before the response is counted once as `499`.
- The in-progress gauge decrements exactly once per request, whichever of `finish` or `close` arrives first.
- `/metrics` is registered before the middleware, so scrapes do not count as traffic.

### Worker: `GET /metrics` on port 9464

The worker had no HTTP server, so it gained a minimal one built on `node:http` that serves only `GET` and `HEAD /metrics`. The port is `WORKER_METRICS_PORT`, default 9464. If the port cannot be bound, the worker logs the error and keeps scanning.

| Metric | Type | Meaning |
|---|---|---|
| `sitepulse_scans_total{outcome}` | counter | Completed scans. `outcome` is `success` or `failure`. Both series exist from start-up |
| `sitepulse_scan_duration_seconds` | histogram | Scan duration, both outcomes |
| `sitepulse_worker_last_scan_timestamp_seconds` | gauge | When the latest scan completed, any outcome. 0 until the first |
| `sitepulse_worker_last_successful_scan_timestamp_seconds` | gauge | When the latest successful scan completed |
| `sitepulse_worker_last_heartbeat_timestamp_seconds` | gauge | Latest heartbeat |

**What "success" and "failure" mean.** A scan is a success when `performScan()` returned, which means the check ran and the result was saved. **A website that is down is still a successful scan.** The worker did its job and recorded "down". A failure means `performScan()` threw, for example on a database error, and nothing was recorded. Website availability is application data served by the API, not a worker metric.

**Why there is a heartbeat.** A separate timer sets the heartbeat gauge every 5 seconds, independent of the scan loop. It distinguishes situations that scan timestamps alone cannot:

| Situation | Heartbeat | Last successful scan |
|---|---|---|
| Healthy | fresh | fresh |
| Healthy, no targets configured | fresh | old or 0 |
| Scan loop stuck | fresh | getting old |
| Process frozen | getting old | getting old |
| Process gone | scrape fails (`up == 0`) | |

**Bounded label cardinality.** Every distinct label combination is a separate time series. Labels are therefore restricted to small fixed sets (method, route template, status code, outcome). Target IDs, URLs, query strings and error text are never labels, and tests assert this. This protects Prometheus memory and prevents a client from inflating metrics by requesting random URLs.

### Exposure

Metrics describe internals and have no authentication, so they stay internal. In Docker Compose and on AWS, only Nginx on port 8080 is published, and it returns 404 for `/api/metrics` in every spelling (a CI script checks eleven variants, including case changes, trailing slashes, `%6detrics` and `../`). On Kubernetes, the worker is exposed only by a ClusterIP Service, and the server is scraped through its ClusterIP Service, never through Nginx.

## 2. Prometheus and kube-state-metrics

Deployed by the `observability` chart into the `observability` namespace. There is no Prometheus Operator and no `ServiceMonitor` or `PrometheusRule` CRD. Configuration is plain Prometheus configuration in ConfigMaps.

**Prometheus** v3.13.7. Scrape and evaluation interval 15 seconds, 7-day retention (also capped at 1536 MB), a 2Gi PVC that Argo CD never prunes or deletes. It runs as a non-root user with a read-only root filesystem.

**Target discovery** is static. The scrape configuration lists fixed in-cluster DNS names, and does not use Kubernetes service discovery:

| Job | Target |
|---|---|
| `sitepulse-server` | `server.sitepulse.svc.cluster.local:3000` |
| `sitepulse-worker` | `worker-metrics.sitepulse.svc.cluster.local:9464` |
| `kube-state-metrics` | `kube-state-metrics.observability.svc.cluster.local:8080` |
| `alertmanager` | `alertmanager.observability.svc.cluster.local:9093` |
| `prometheus` | `localhost:9090` |

With a single replica of each component, this is enough and keeps RBAC minimal, since Prometheus itself needs no Kubernetes API access. It would not scale to dynamic Pod discovery or multiple replicas. A Service-level target hides individual replicas.

**kube-state-metrics** v2.21.0 reads the Kubernetes API and exposes object state as metrics: Pod phase, container restarts, desired versus available replicas, PVC status, node conditions. It collects eight resource types (deployments, jobs, namespaces, nodes, PVCs, pods, replicasets, services). Its ClusterRole allows only `list` and `watch`, and **does not include Secrets**. It is the reason the second AppProject may create a ClusterRole.

**Two kinds of metrics.** Application metrics (`sitepulse_*`) describe what SitePulse does. kube-state-metrics describes what Kubernetes thinks about the objects running it. kube-state-metrics does not measure CPU or memory, and no node exporter or cAdvisor scrape is configured, so there is no resource-usage dashboard.

Access is through `kubectl port-forward -n observability svc/prometheus 9090:9090`. Every Service is ClusterIP.

## 3. Grafana

Grafana 13.4.0, with its own 1Gi PVC (protected from pruning), a non-root user (uid 472), a read-only root filesystem, sign-up and anonymous access disabled, and analytics and update checks off. The admin password comes from a hand-made Secret, `grafana-admin`.

**Everything is provisioned from Git. Nothing is created in the UI.**

| Provisioned item | Source |
|---|---|
| Datasource `Prometheus`, uid `sitepulse-prometheus`, default, not editable | `templates/grafana-provisioning.yaml` |
| Dashboard provider `sitepulse`, folder `SitePulse`, `allowUiUpdates: false`, `disableDeletion: true` | same |
| Dashboard `sitepulse-overview` | [`dashboards/sitepulse-overview.json`](https://github.com/ananthu-sunil/sitepulse/blob/main/infra/helm/observability/dashboards/sitepulse-overview.json), shipped as a ConfigMap |

The fixed datasource uid is what makes the JSON reproducible. Every panel refers to the uid and not to an ID that Grafana would generate. Changing the dashboard means editing JSON, merging, and letting Argo CD roll the Pod, because a checksum annotation changes with the content.

`GF_PLUGINS_PREINSTALL_DISABLED=true` stops Grafana from downloading default plugins at start-up. Those downloads timed out in the cluster and delayed start-up, and SitePulse uses only the built-in Prometheus datasource ([challenge 9](CHALLENGES-AND-LEARNINGS.md#9-grafana-start-up-was-slow)).

The dashboard "SitePulse - Application & Infrastructure Overview" refreshes every 30 seconds and has three rows.

| Row | Panels |
|---|---|
| API server | Request rate, 5xx error ratio, p95 latency, requests in progress. Requests per second by route and by status code. Latency p50, p95, p99. Latency p95 by route |
| Worker | Heartbeat age, last scan age, last successful scan age, scan failure ratio. Scans per second by outcome. Scan duration p50 and p95. Worker liveness versus progress |
| Kubernetes and scrape health | Scrape targets up. Pods by phase. PVC status. Desired versus available replicas. Container restarts in the last hour. A table of missing replicas and restarts |

The row split is the application-versus-infrastructure distinction. The "liveness versus progress" panel puts the heartbeat age next to the last successful scan age, which is how a live-but-stuck worker is told apart from a healthy one.

## 4. Alerting: rules, Alertmanager and Slack

### Alert rules

Ten native Prometheus alert rules in [`rules/sitepulse-alerts.yml`](https://github.com/ananthu-sunil/sitepulse/blob/main/infra/helm/observability/rules/sitepulse-alerts.yml), loaded through `rule_files`. Every rule has `severity`, `component`, a summary, a description and a runbook link.

| Alert | Severity | Condition | For |
|---|---|---|---|
| `SitePulseAPIDown` | critical | `up{job="sitepulse-server"} == 0` | 2m |
| `SitePulseWorkerMetricsDown` | critical | `up{job="sitepulse-worker"} == 0` | 3m |
| `SitePulseWorkerHeartbeatMissing` | critical | The worker answers scrapes but the heartbeat is over 2 min old or absent | 2m |
| `SitePulseWorkerScanStalled` | warning | Last successful scan more than 10 min old, ignoring the initial 0 | 5m |
| `SitePulseHighAPIErrorRate` | warning | More than 5 % of responses are 5xx over 5 min, with at least 20 requests | 10m |
| `SitePulseHighAPILatency` | warning | API p95 above 1 s, matched routes only, with at least 20 requests | 10m |
| `SitePulseHighScanFailureRate` | warning | More than 20 % of scans fail over 10 min, with at least 10 scans | 10m |
| `SitePulseDeploymentReplicasUnavailable` | warning | Desired minus available replicas above 0 in `sitepulse` | 10m |
| `SitePulseContainerRestarting` | warning | Three or more restarts in 15 min in `sitepulse` or `observability` | 5m |
| `PrometheusTargetMissing` | warning | Any target has `up == 0` | 5m |

The design avoids misleading alerts. Every rule has a `for` period longer than a normal rollout. Ratios have a minimum-traffic condition, so one failed request out of two does not page. `0/0` evaluates to NaN, which never compares true. The scan-stall rule ignores a timestamp of 0, otherwise every restart would look like decades without a scan. The heartbeat rule requires `up == 1`, so a dead endpoint triggers only the more specific "metrics down" alert.

One documented limitation: the worker exports no "active targets" metric. If every target is deactivated on purpose for more than 10 minutes, the scan-stall alert fires and must be silenced.

### Alertmanager

Alertmanager v0.35.1, one replica, clustering disabled, `Recreate` rollout (two unclustered instances would both notify). Its state (silences and notification log) is on a 64Mi `emptyDir`, so it survives container restarts but **not** a new Pod. Active silences are lost on a rollout. A PVC was rejected as not worth the extra volume to protect on a local single-user cluster.

[`alertmanager/alertmanager.yml`](https://github.com/ananthu-sunil/sitepulse/blob/main/infra/helm/observability/alertmanager/alertmanager.yml):

| Setting | Value |
|---|---|
| Grouping | `[alertname, component]`, so three restarting Pods of one component become one message |
| Routing | `critical` to `slack-critical` (red, `group_wait` 10 s, repeat 1 h). `warning` to `slack-warning` (yellow). Anything else to `slack-default` (blue). Default repeat 4 h |
| Resolved | `send_resolved: true` |
| Inhibition 1 | A critical alert suppresses warnings with the same `component` |
| Inhibition 2 | `SitePulseAPIDown` and `SitePulseWorkerMetricsDown` suppress `PrometheusTargetMissing` for the same `job` |

### Slack

All three receivers post to one Slack incoming webhook. The URL lives only in the hand-made Secret `alertmanager-slack`, mounted as a file and read through `api_url_file`. It is not in Git, Helm values or a ConfigMap, and a CI check searches the repository for a committed webhook. Alertmanager redacts the URL in its logs and status output. A Slack incoming webhook is bound to one channel, so `channel: "#sitepulse-alerts"` documents intent only.

### Who does what

| Responsibility | Prometheus | Grafana | Alertmanager |
|---|---|---|---|
| Stores metrics and evaluates alert rules | yes | no | no |
| Visualizes metrics | basic expression browser | yes | no |
| Groups, deduplicates, inhibits, silences, routes | no | no | yes |
| Sends Slack notifications and reports resolution | no | no | yes |

Grafana only queries Prometheus here. No Grafana alert rules or contact points are provisioned, so Grafana does not evaluate or send these alerts.

## 5. Monitoring flow

```mermaid
flowchart LR
    subgraph SRC["Sources"]
        direction TB
        S["SitePulse server<br/>sitepulse_http_* metrics"]
        W["SitePulse worker<br/>sitepulse_scans_*, heartbeat"]
        K["Kubernetes objects"]
        KSM["kube-state-metrics<br/>kube_pod_*, kube_deployment_*"]
        K -->|"API list and watch"| KSM
    end

    P["Prometheus<br/>TSDB storage<br/>PromQL<br/>rule evaluation every 15s"]
    G["Grafana<br/>dashboards in Git"]
    A["Alertmanager<br/>group, inhibit, route"]
    SL["Slack channel"]
    OP["Operator<br/>port-forward"]

    S -->|"pull /metrics"| P
    W -->|"pull /metrics"| P
    KSM -->|"pull /metrics"| P
    P -->|"query API"| G
    P -->|"firing alerts"| A
    A -->|"critical or warning, resolved"| SL
    G --> OP
```

The sequence for one incident, a stuck worker:

1. The scan loop hangs. The heartbeat timer keeps ticking, so `SitePulseWorkerHeartbeatMissing` does not fire, and the last-successful-scan timestamp ages.
2. After more than 10 minutes plus a 5-minute `for`, Prometheus fires `SitePulseWorkerScanStalled` to Alertmanager.
3. Alertmanager waits 30 seconds for related alerts, then posts a yellow message to Slack with the runbook link. It posts a green resolved message later.
4. In Grafana, the "Worker liveness vs progress" panel shows a fresh heartbeat beside a growing scan age, which points to a stuck loop and not a dead process.

## 6. What was tested and what was not

This section is deliberately specific, because the repository's own testing records are. Four levels of assurance are kept apart, and a component can sit at a different level from the one next to it.

| Level | Meaning | Components at this level |
|---|---|---|
| Implemented in Git | The configuration exists in the repository | All of them |
| Verified in CI | A passing GitHub Actions check validates it statically or with unit tests | Application metrics, Nginx metrics block, Prometheus config and rules, Alertmanager config, dashboard JSON and queries, Helm and Argo CD manifests |
| Verified at run time on Kind or Docker | A person ran it and recorded the result | Prometheus and kube-state-metrics (Kind, under Argo CD). Grafana and Alertmanager (Docker only) |
| Verified against the real service | The real external system received the result | Nothing. Real Slack delivery has not been verified |

The AWS deployment is not part of this evidence. The Prometheus stack was never deployed on AWS. The metrics endpoints are in the images that ran there, but nothing scraped them, and the successful AWS deployment logs say nothing about observability.

| Component | Test | Result |
|---|---|---|
| Application metrics | Unit and integration tests with a strict exposition-format parser, bounded labels, failure paths, graceful shutdown | Part of CI |
| Nginx metrics block | Real images on a private network, eleven path variants | CI |
| Prometheus config and rules | `promtool check config`, `check rules`, and `promtool test rules` unit tests for every alert including cases that must not fire | CI |
| Alertmanager config | `amtool check-config` against the rendered ConfigMap | CI |
| Dashboard | JSON validity, only existing metric names, and every query parsed by a real Prometheus | CI |
| Prometheus and kube-state-metrics under Argo CD | Throwaway Kind cluster. Four targets up, no RBAC errors, data kept across restart, self-heal | Manual, recorded in the repository |
| Grafana | Docker only, no Kubernetes. Anonymous access rejected (401), datasource and dashboard provisioned, all 20 API and worker queries returned real data | Manual, recorded |
| Alerting path | Docker only. Real alerts fired in Prometheus, reached Alertmanager, were routed by severity, grouped, inhibited and silenced. **A local HTTP server stood in for Slack** | Manual, recorded |
| Failed delivery | Stand-in stopped. Alertmanager logged the failure with the URL redacted | Manual, recorded |

**Not verified, according to the repository:**

- Delivery to a real Slack workspace. The repository says no webhook was available and gives a test procedure. I have no evidence of a notification arriving in a real workspace, so this stays **not verified**.
- Alertmanager and Grafana running in Kubernetes under Argo CD. The Docker tests used the same rendered configuration and Kubernetes-equivalent DNS names, but not a cluster.
- The seven Kubernetes dashboard panels with real kube-state-metrics data in Grafana. The alert rules that use kube-state-metrics are covered by `promtool` unit tests with synthetic series.
- Prometheus behavior at the 7-day or size retention limit.

Everything in this document that depends on those items describes the implementation, not an observed end-to-end result.
