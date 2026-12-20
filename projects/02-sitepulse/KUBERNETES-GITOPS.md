# SitePulse on Kubernetes: Kind, Helm and Argo CD

This document covers the **Kubernetes deployment path**: a single-node Kind cluster on my workstation, two Helm charts, and Argo CD reconciling them from Git. It is a local learning and validation environment. It is **not** a cloud-managed or production cluster, and it is unrelated to the [AWS deployment](AWS-DEPLOYMENT.md), which uses Docker Compose on EC2.

Sources: [`infra/kubernetes/local`](https://github.com/ananthu-sunil/sitepulse/tree/main/infra/kubernetes/local), [`infra/helm`](https://github.com/ananthu-sunil/sitepulse/tree/main/infra/helm), [`infra/argocd`](https://github.com/ananthu-sunil/sitepulse/tree/main/infra/argocd). Commit `ca5ce69`. The metrics, Grafana and alerting parts of the observability chart are in [OBSERVABILITY.md](OBSERVABILITY.md).

## Contents

1. [Why Kubernetes, and why Kind](#1-why-kubernetes-and-why-kind)
2. [The three stages](#2-the-three-stages)
3. [Cluster and namespaces](#3-cluster-and-namespaces)
4. [Workloads](#4-workloads)
5. [Configuration, Secrets and persistence](#5-configuration-secrets-and-persistence)
6. [Helm charts](#6-helm-charts)
7. [Argo CD](#7-argo-cd)
8. [Sync order and the migration Job](#8-sync-order-and-the-migration-job)
9. [Helm versus Argo CD](#9-helm-versus-argo-cd)
10. [What happens when a manifest changes in Git](#10-what-happens-when-a-manifest-changes-in-git)
11. [Operational precautions](#11-operational-precautions)
12. [What was verified and what was not](#12-what-was-verified-and-what-was-not)

---

## 1. Why Kubernetes, and why Kind

The AWS path ends at a single host running Docker Compose. That is a reasonable cost-conscious design, but it does not exercise the platform skills that Cloud and Platform Engineering roles ask for: declarative workloads, probes, rollout ordering, resource limits, RBAC, GitOps and cluster-level observability. I added a Kubernetes path to learn those against a real application with real ordering constraints (a database, migrations that must precede the app, two processes with different probe needs).

Kind (Kubernetes in Docker) was chosen because it costs nothing, starts in minutes, can be deleted and recreated, and runs a real Kubernetes API server. The trade-offs are that it is single-node, has no cloud load balancer or managed storage, and uses a local storage class. Nothing in this path demonstrates high availability or a managed control plane.

The cluster configuration ([`kind-config.yaml`](https://github.com/ananthu-sunil/sitepulse/blob/main/infra/kubernetes/local/kind-config.yaml)) pins the node image by digest, maps host port `127.0.0.1:8080` to node port 30080 (so the app is reachable only from my machine), and raises two kubeadm timeouts to 4 minutes, because cluster creation failed in 5 of 7 attempts on Docker Desktop with the defaults (see [challenge 8](CHALLENGES-AND-LEARNINGS.md#8-kind-cluster-creation-failed-on-docker-desktop)).

## 2. The three stages

The Kubernetes work was built in three steps, and the earlier ones remain in the repository.

| Stage | Location | What it adds |
|---|---|---|
| Plain manifests | `infra/kubernetes/local/*.yaml` | The basic objects. Ordering is manual: PostgreSQL, then the migration Job, then server and worker, then client. `kubectl apply -f .` on the directory is explicitly warned against, because it would start the app before migrations |
| Helm chart | `infra/helm/sitepulse` | Packaging and values. Ordering is enforced inside the cluster by init containers |
| Argo CD | `infra/argocd` | Continuous reconciliation from Git, with sync waves for ordering |

Use one of these per namespace, not several.

## 3. Cluster and namespaces

| Namespace | Contents | Created by |
|---|---|---|
| `argocd` | Argo CD v3.6.6 (pinned manifest), the AppProjects and Applications | `kubectl create namespace`, server-side apply of the official install manifest |
| `sitepulse` | PostgreSQL, migration Job, server, worker, client | By hand |
| `observability` | Prometheus, kube-state-metrics, Grafana, Alertmanager | By hand |

Namespaces are created by hand because the AppProjects do not allow Argo CD to create cluster-scoped objects such as Namespaces.

## 4. Workloads

All in namespace `sitepulse`, from `infra/helm/sitepulse`.

| Workload | Kind | Service | Notes |
|---|---|---|---|
| `postgres` | Deployment (1 replica), PVC `postgres-data` 1Gi | `postgres` ClusterIP 5432 | Image `postgres:17`. `pg_isready` readiness and liveness probes |
| `sitepulse-migrate-<n>` | Job (Sync hook under Argo CD) | none | Server image, `node backend/dist/db/migrate-cli.js`. Waits for `pg_isready` in an init container |
| `server` | Deployment | `server` ClusterIP 3000 | Readiness `GET /ready`, liveness `GET /health`. Init container waits for migrations |
| `worker` | Deployment | `worker-metrics` ClusterIP 9464 | No HTTP probes (no user-facing HTTP port). Init container waits for migrations. Metrics Service is scraped by Prometheus |
| `client` | Deployment | `client` NodePort 80, node port 30080 under Kind values | Nginx. Init container waits for the server to be ready |

Every Pod has CPU and memory requests and limits. The Node containers run as uid 100 and gid 101 with `runAsNonRoot`, `seccompProfile: RuntimeDefault`, no privilege escalation and all capabilities dropped. Only the client is reachable from outside the cluster, and only on the loopback interface.

## 5. Configuration, Secrets and persistence

**ConfigMaps.** `sitepulse-config` holds non-secret settings (`NODE_ENV`, `PORT`, pool settings, `SCAN_INTERVAL_MS`, the path `DATABASE_URL_FILE`). `sitepulse-scripts` holds the `wait-for-migrations` script. Neither holds a credential.

**Secrets.** The Secret `sitepulse-database` has two keys, `password` and `database_url`. It is **not** in Git and not managed by Argo CD. It is created by hand with a random hexadecimal password generated locally, and the commands are in the Argo CD README (PowerShell and Bash variants). It is mounted read-only as a file, and the application reads it through `DATABASE_URL_FILE=/run/secrets/database_url`, exactly as on AWS, so the same application code path serves both. The AppProject's resource whitelist does not include `Secret`, so even a mistaken commit could not make Argo CD manage one. `secret.template.yaml.example` documents the shape only.

The same pattern applies in `observability`: the Secrets `grafana-admin` and `alertmanager-slack` are created by hand before the first sync.

**Persistence.** PostgreSQL's data is the PVC `postgres-data` (1Gi, default Kind storage class). Prometheus (2Gi) and Grafana (1Gi) have PVCs too. All three carry the Argo CD annotation `Prune=false,Delete=false`. Kind's storage class binds a volume only when a Pod first uses it, which shapes the sync waves ([section 8](#8-sync-order-and-the-migration-job)).

## 6. Helm charts

| Chart | Path | Version | Contents |
|---|---|---|---|
| `sitepulse` | [`infra/helm/sitepulse`](https://github.com/ananthu-sunil/sitepulse/tree/main/infra/helm/sitepulse) | 0.3.0 | `templates/` for ConfigMaps, postgres, migration Job, server, worker, client. `files/wait-for-migrations.cjs` |
| `observability` | [`infra/helm/observability`](https://github.com/ananthu-sunil/sitepulse/tree/main/infra/helm/observability) | 0.3.0 | Templates for Prometheus, kube-state-metrics, Grafana, Alertmanager. `rules/`, `alertmanager/` and `dashboards/` files shipped as ConfigMaps |

`values.yaml` holds defaults. `values-kind.yaml` overrides three things for Kind: image tags `:kind`, `pullPolicy: Never`, and the client NodePort 30080. Resource names are fixed (not derived from the release name), because Nginx proxies to the hostname `server` and the database URL points at `postgres`. The consequence, documented in the chart, is one release per namespace.

The charts use no external dependencies, no Prometheus Operator and no CRDs. The observability chart writes plain Prometheus and Alertmanager configuration, which keeps the Argo CD project small and the configuration readable.

Commands for using the chart directly with Helm (without Argo CD):

```powershell
helm lint infra/helm/sitepulse --strict -f infra/helm/sitepulse/values-kind.yaml
helm template sitepulse infra/helm/sitepulse --namespace sitepulse -f infra/helm/sitepulse/values-kind.yaml
```

CI runs both lint and render for the default and Kind values on every pull request, then validates the rendered output against the schemas of the Kubernetes version used by the Kind node with `kubeconform`.

## 7. Argo CD

Four manifests in [`infra/argocd`](https://github.com/ananthu-sunil/sitepulse/tree/main/infra/argocd), applied together with `kubectl apply -f infra/argocd/`.

| File | Object | Constraint |
|---|---|---|
| `00-appproject.yaml` | AppProject `sitepulse` | One source repository. One destination, namespace `sitepulse`. `clusterResourceWhitelist: []` (nothing cluster-scoped). Allowed kinds: ConfigMap, Service, PersistentVolumeClaim, Deployment, Job |
| `10-application.yaml` | Application `sitepulse` | Chart `infra/helm/sitepulse`, `targetRevision: main`, `values-kind.yaml`, release name `sitepulse` |
| `20-observability-appproject.yaml` | AppProject `sitepulse-observability` | One source repository. Destination namespace `observability`. Cluster-scoped kinds limited to ClusterRole and ClusterRoleBinding. Namespaced kinds ConfigMap, PVC, Service, ServiceAccount, Deployment. No Secrets, no Namespaces, no CRDs |
| `30-observability-application.yaml` | Application `sitepulse-observability` | Chart `infra/helm/observability`, `targetRevision: main` |

**Why two AppProjects.** kube-state-metrics needs a read-only cluster-wide view, which requires a ClusterRole and ClusterRoleBinding. Putting that permission in the application's project would widen it for everything. A second project grants exactly those two cluster-scoped kinds to the observability Application, and the application project keeps its empty list. This is least privilege applied to the GitOps controller. The repository is public, so Argo CD reads it anonymously and no repository credentials are configured anywhere.

**Sync policy** (identical on both Applications):

| Setting | Effect |
|---|---|
| `automated` | Argo CD syncs when Git changes, without a manual command. It polls about every three minutes |
| `prune: true` | Resources deleted from Git are deleted from the cluster. The PVCs are exempt through `Prune=false` |
| `selfHeal: true` | Manual changes to tracked resources (`kubectl scale`, `edit`, `patch`) are reverted |
| `PruneLast=true` | Pruning happens only after every wave has been applied and is healthy |
| `retry` | 3 attempts with backoff from 30 seconds to 5 minutes, then the sync stays failed until the next change or a manual sync |
| No `resources-finalizer` | Deleting an Application leaves its resources running. This is deliberate protection for the database |

Install (pinned version, server-side apply because some CRDs are too large for client-side apply):

```powershell
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.6/manifests/install.yaml
kubectl wait --for=condition=Available deployment --all -n argocd --timeout=15m
```

The first start took more than ten minutes in testing because several images are pulled.

UI access is through `kubectl port-forward service/argocd-server -n argocd 8443:443` only. The Service is not changed to NodePort or LoadBalancer.

## 8. Sync order and the migration Job

Argo CD applies resources in **sync waves** and waits for each wave to be healthy before starting the next.

| Wave | Resources | Waits for |
|---|---|---|
| -1 | ConfigMaps | Applied |
| 0 | PVC, Service and Deployment `postgres` | PostgreSQL ready, PVC Bound |
| 1 | Job `sitepulse-migrate-1` (Sync hook) | Job completed |
| 2 | `server` and `worker` | Server ready (`/ready`) |
| 3 | `client` | Client ready |

Design reasoning from the repository:

- **Why the Job is a Sync hook.** Under `helm template`, `.Release.Revision` is always 1, so the Job name never changes, and an ordinary Job would fail with `field is immutable` when its image changed. As a hook with `BeforeHookCreation`, Argo CD deletes the old Job and creates a new one on every sync. The migration runner skips applied migrations, so running it every time is safe.
- **Why not a PreSync hook.** It would run before PostgreSQL exists on a fresh install.
- **Why the PVC shares wave 0 with PostgreSQL.** Kind binds a volume only when a Pod uses it, and Argo CD treats a PVC as healthy only when Bound. An earlier wave would wait forever.
- **A failed migration stops the sync.** Waves 2 and 3 are not applied, so the old server and worker keep serving. Failed Job Pods are kept so the error can be read.
- **The init containers stay** even though waves exist. They protect the order when Pods restart outside a sync, and when the chart is used with plain Helm.

## 9. Helm versus Argo CD

They solve different problems and are used together.

| | Helm | Argo CD |
|---|---|---|
| Question it answers | How are these manifests parameterized and packaged? | Does the cluster match Git, and if not, what must change? |
| Mechanism | Templates plus values produce manifests | A controller compares rendered manifests with live objects and applies the difference |
| When it acts | When someone runs a command | Continuously |
| Drift | Does not notice manual changes | Detects them, and with self-heal reverts them |
| State record | A Helm release record in the cluster | The Application object and the Git revision |

Argo CD runs `helm template` and applies the output itself. It never runs `helm install`, so `helm list` shows nothing for an Argo CD-managed app, and `helm upgrade` or `helm rollback` must not be used on that namespace. Helm's sync-wave ordering annotations are ignored by plain Helm, which is why the charts also contain init containers.

## 10. What happens when a manifest changes in Git

For the example "scan every 10 seconds instead of 5", edit `config.scanIntervalMs` in `values-kind.yaml`, open a pull request, and merge to `main`.

1. CI on the pull request has already linted and rendered the chart and validated the manifests and Argo CD objects.
2. Argo CD's repo-server notices the new commit on `main` (polling, about three minutes, or on refresh) and renders the chart.
3. The application controller compares the rendered manifests with live state and marks the Application OutOfSync.
4. Because auto-sync is on, it syncs in wave order: the ConfigMap changes, PostgreSQL is unchanged, the migration hook runs (and finds nothing to do), the server and worker roll with the new setting, then the client.
5. The Application returns to Synced and Healthy.

In the repository's test run (on a test branch), Argo CD picked up the commit 11 seconds after the push and was Synced and Healthy after 89 seconds. If someone edits the ConfigMap with `kubectl` instead, self-heal reverts it. In testing the ConfigMap was restored in about 4 seconds and a scaled-down worker in about 8. `kubectl rollout restart` is not treated as drift.

**Rollback is a Git operation:** `git revert`, merge, and Argo CD syncs back. `argocd app rollback` is refused while auto-sync is on. Migrations are never rolled back, so an older image must work with the newer schema.

For application code changes, Kind images use the fixed tag `:kind`, so Git does not change. The documented procedure is to rebuild, `kind load docker-image`, sync, then restart the server and worker. A unique image tag committed to `values-kind.yaml` would make it a normal Git change. This is a limitation of the local, registry-less setup.

## 11. Operational precautions

**PostgreSQL data and the PVC.**

- Never run `kubectl delete namespace sitepulse`, `kubectl delete pvc postgres-data -n sitepulse`, or `kind delete cluster` unless the data is disposable. Each deletes the database.
- Never run `helm uninstall` on an Argo CD-managed app. It deletes the resources, and it is not how that app is managed.
- Deleting the Argo CD Application is safe by design (no finalizer, `Delete=false` on the PVC), and it leaves SitePulse running.
- Argo CD adoption of an existing Helm install was tested and kept the same PVC and data.

**Secrets and the database password.**

- Create the Secret **before** PostgreSQL first starts. PostgreSQL sets the password only when it initializes an empty data directory. Recreating the Secret with a different password later does not change the password inside an existing database, and the application then fails to authenticate.
- If SitePulse already runs in a namespace, do not recreate the Secret.
- Do not commit a filled-in Secret manifest. The repository ships only a template with placeholders.

**Other known behavior.**

- The server and worker exit when PostgreSQL closes idle connections, because the application's connection pool has no `error` handler. Kubernetes restarts them and they reconnect. This is existing application behavior that the Kubernetes work did not change.
- Single-replica PostgreSQL on a local PVC is a development setup, not a production database.

## 12. What was verified and what was not

From the repository's own test records:

| Verified | How |
|---|---|
| Helm chart: lint, template, server-side dry run, install, upgrade, rollback, uninstall with PVC kept, reinstall on the same volume, ordering with a slow migration | On Kind v0.33.0 with node v1.36.4 and Helm v4.3.3 |
| Argo CD adopting a Helm install, clean install, Git-driven change, self-heal, failing migration, recovery by revert | On a separate Kind test cluster, Argo CD v3.6.6, Application pointed at a test branch |
| Observability Applications Synced and Healthy with the restricted projects, four Prometheus targets up, self-heal of kube-state-metrics | On another throwaway Kind cluster, Application pointed at a feature branch |

Not verified, according to the repository:

- Adopting a deployment made with the **plain manifests**. The documented procedure was not run.
- Argo CD tracking `main` itself. The tests used branches.
- Grafana and Alertmanager running in Kubernetes under Argo CD. They were tested with Docker (see [OBSERVABILITY.md](OBSERVABILITY.md#6-what-was-tested-and-what-was-not)).
- EKS, an Ingress controller, multiple releases in one namespace, NetworkPolicies, autoscaling.
