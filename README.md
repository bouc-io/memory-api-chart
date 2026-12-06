# Memory API Chart

Helm chart for deploying the Memory API Server on Kubernetes. It was originally forked from the retired `chatbot-api-chart` and adapted for the memory service, including `pgvector` database support, so it still shares that chart's values layout with its siblings.

## What it deploys

A stateless Deployment plus a ClusterIP Service, backed by a bundled **PostgreSQL** database on
the `pgvector/pgvector` image, since memory retrieval needs the `vector` extension.

| Object | Name |
|---|---|
| Deployment | `<release>-memory-api-chart` |
| Service | `<release>-memory-api-chart` (port 80 to container port `environment.PORT`, 3000) |
| ServiceAccount | `<release>-memory-api-chart` (when `serviceAccount.create`) |
| HorizontalPodAutoscaler | `<release>-memory-api-chart` (when `autoscaling.enabled`) |
| Ingress | `<release>-memory-api-chart` (when `ingress.enabled`) |
| PostgreSQL StatefulSet / Service | `memory-api-chart-db` (PVC `data-memory-api-chart-db-0`) |

The container name inside the pod is `{{ .Chart.Name }}`, i.e. `memory-api-chart`, so use
`-c memory-api-chart` with `kubectl exec`. The Postgres pod is `memory-api-chart-db-0`.

## Values

Values live in three files. There is no plain `values.yaml`.

| File | Purpose |
|---|---|
| `base.values.yaml` | Common defaults shared across environments |
| `lcl.values.yaml` | Local overlay: `NODE_ENV: development`, ingress host `memory-chart.local` |
| `snbx.values.yaml` | Sandbox overlay: `NODE_ENV: production`, 2 replicas, TLS ingress |

> In the cluster, FluxCD supplies values from generated ConfigMaps via `valuesFrom:`, not from these
> files directly. They are the source the ConfigMaps are generated from.

### Image

`image.registry` and `image.repository` are separate values, joined by the `memory-api-chart.image`
helper, so a relocating operator overrides only the registry half, per release or through
`global.imageRegistry`. `image.tag` is rewritten in git by FluxCD's ImageUpdateAutomation.

### Database

The bundled database is the CloudPirates
[`postgres`](https://github.com/CloudPirates-io/helm-charts/tree/main/charts/postgres) chart 0.22.1
on the `pgvector/pgvector:0.8.1-pg18-trixie` image (the official `postgres:18` image plus the `vector` extension, multi-arch), pinned exactly in `Chart.yaml`. It replaced the deprecated Bitnami `postgresql`
subchart.

| Key | Meaning |
|---|---|
| `database.existingSecret` | **Required.** The Secret the app reads `DATABASE_URL` from (`boucio-memory-db-secret`, written by External Secrets) |
| `postgres.enabled` | `true` bundles the database, `false` drops it (external database) |
| `postgres.fullnameOverride` | `memory-api-chart-db`: the StatefulSet, the Service `DATABASE_URL` points at, and the PVC `data-memory-api-chart-db-0` |
| `postgres.auth.username` / `postgres.auth.database` | Per environment (`ps_memory` / `ps_memory_db` on local). Must match the DSN the ExternalSecret assembles, since the two build the same connection string from opposite ends |
| `postgres.auth.existingSecret` | The same Secret; the database takes its `password` key |
| `postgres.image.repository` / `.tag` | `pgvector/pgvector` / `0.8.1-pg18-trixie`. The chart reads the major version from the `pg18` in the tag |

No credential is in the chart or in a ConfigMap. No NetworkPolicy and no PodDisruptionBudget are
rendered: the database is protected by its password and Istio STRICT mTLS.

**External database:** set `postgres.enabled: false` and point the ExternalSecret's `DATABASE_URL`
at the instance; nothing changes on the app side. Istio egress is `REGISTRY_ONLY`, so an instance
outside the cluster also needs a `ServiceEntry` (not wired yet).

### Key values

| Key | Description |
|---|---|
| `service.port` | Service port, 80 |
| `environment.PORT` | Container port, 3000 |
| `database.existingSecret` / `postgres.enabled` | Database connection and bundled PostgreSQL toggle (see [Database](#database)) |
| `environment` | App env vars (see `memory-api-server/.env.example` for the full reference) |

## Probes

`livenessProbe` and `readinessProbe` render only when set in values, and the shipped values leave
both unset. Pods count as ready as soon as the container starts.

## Local usage

```bash
helm dependency build                        # fetch the postgres subchart
helm lint . -f base.values.yaml -f lcl.values.yaml
helm template test . -f base.values.yaml -f lcl.values.yaml
helm install memory-api . -f base.values.yaml -f lcl.values.yaml
```

The values files layer: `base` first, then exactly one environment file.

> The chart must be published to the chart registry by CI before FluxCD can reconcile it. Pushing
> chart source to git is not enough.

## License

[Elastic License 2.0](./LICENSE) — source-available; not OSI open source.
