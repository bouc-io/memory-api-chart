# memory-api-chart

Helm chart for **memory-api-server**, the bouc.io memory service: durable user memories stored
with pgvector embeddings, searched by the agent at run time and written by the distiller.

Part of the [bouc.io AI
platform](../../../documentation/getting-started/README.md#ai-assistant-platform).

## What it deploys

A stateless Deployment plus a ClusterIP Service, backed by a bundled **PostgreSQL** database on
the `pgvector/pgvector` image, since memory retrieval needs the `vector` extension (see
[Database](#database)).

| Object | Name |
|---|---|
| Deployment | `memory-api-chart` |
| Service | `memory-api-chart` (port 80 to container port `environment.PORT`) |
| ServiceAccount | `memory-api-chart` (when `serviceAccount.create`) |
| PodDisruptionBudget | `memory-api-chart-pdb` (when `pdb.create`) |
| Ingress | `memory-api-chart` (when `ingress.enabled`) |
| PostgreSQL StatefulSet / Service | `memory-api-chart-db` (pod `memory-api-chart-db-0`, PVC `data-memory-api-chart-db-0`) |

Names assume FluxCD's `releaseName: memory-api-chart`, which is also the Service name other
workloads and Istio route to; any other release name `<release>` gives `<release>-memory-api-chart`.
The container is named `memory-api-chart` either way, so use `-c memory-api-chart` with `kubectl
exec`.

The PodDisruptionBudget covers the app pods and allows one unavailable pod by default, so a node
drain can always evict a single-replica pod.

## Values

Values live in three files. There is no plain `values.yaml`, so always pass `base` plus exactly
one environment file, `helm lint` included.

| File | Purpose |
|---|---|
| `base.values.yaml` | Defaults shared by every environment |
| `lcl.values.yaml` | Local cluster overrides |
| `snbx.values.yaml` | Sandbox cluster overrides |

> In the cluster, FluxCD supplies values from generated ConfigMaps via `valuesFrom:`, not from these
> files directly. They are the source the ConfigMaps are generated from.

### Image

`image.registry` and `image.repository` are separate values, joined by the `memory-api-chart.image`
helper, so a relocating operator overrides only the registry half, per release or through
`global.imageRegistry`. A `repository` whose first path segment already looks like a host is used
verbatim. An empty `image.tag` falls back to the chart's `appVersion`. In the cluster, FluxCD image
automation sets the tag on the HelmRelease in `fluxcdboucio`, so the tag in these files only matters
for a manual install.

### App configuration

Non-secret settings are the `environment` block, rendered into the Deployment. What each variable
means is in `memory-api-server/.env.example`.

### Database

The bundled database is the CloudPirates
[`postgres`](https://github.com/CloudPirates-io/helm-charts/tree/main/charts/postgres) chart
on the `pgvector/pgvector` image (the official `postgres` image plus the `vector` extension,
multi-arch). The chart version is pinned in `Chart.yaml` and the image tag in `base.values.yaml`.
It replaced the deprecated Bitnami `postgresql` subchart.
Its names come from `postgres.fullnameOverride`, so they do not depend on the release name.

| Key | Meaning |
|---|---|
| `database.existingSecret` | **Required.** The Secret the app reads `DATABASE_URL` from (`boucio-memory-db-secret`, written by External Secrets) |
| `postgres.enabled` | `true` bundles the database, `false` drops it (external database) |
| `postgres.fullnameOverride` | `memory-api-chart-db`: the StatefulSet, the Service `DATABASE_URL` points at, and the PVC `data-memory-api-chart-db-0` |
| `postgres.auth.username` / `postgres.auth.database` | Per environment (`ps_memory` / `ps_memory_db` on local). Must match the DSN the ExternalSecret assembles, since the two build the same connection string from opposite ends |
| `postgres.auth.existingSecret` | The same Secret; the database takes its `password` key |
| `postgres.image.repository` / `.tag` | `pgvector/pgvector` and its tag. The chart reads the PostgreSQL major version from the `pgNN` part of the tag |

No credential is in the chart or in a ConfigMap. A missing `database.existingSecret`, or a value
from before the Bitnami exit (`postgresql.auth.existingSecret`), fails the render with an explicit
message instead of deploying half-configured. The bundled database renders no NetworkPolicy and no
PodDisruptionBudget of its own: it is protected by its password and Istio STRICT mTLS.

**External database:** set `postgres.enabled: false` and point the ExternalSecret's `DATABASE_URL`
at the instance; nothing changes on the app side. Istio egress is `REGISTRY_ONLY`, so an instance
outside the cluster also needs a `ServiceEntry` (not wired yet).

### Annotations

- `deploymentAnnotations` carries `reloader.stakater.com/auto: "true"`. A `secretKeyRef` env var is
  read once at pod start, so a rotated database password only takes effect after a restart, which
  Reloader triggers. Inert if Reloader is not installed.
- `podAnnotations` carries the Prometheus scrape trio (`prometheus.io/scrape`, `path`, `port`). The
  port must match `environment.PORT`, or the app metrics are silently never collected.

## Probes

`livenessProbe` and `readinessProbe` come from values, and the shipped values set none, so pods
count as ready as soon as the container starts. Set them per environment for real health gating.

## Local usage

```bash
helm dependency build                 # fetch the subcharts
helm lint . -f base.values.yaml -f lcl.values.yaml
helm template memory-api-chart . -f base.values.yaml -f lcl.values.yaml
helm install memory-api-chart . -f base.values.yaml -f lcl.values.yaml
```

Swap `lcl.values.yaml` for `snbx.values.yaml` on the sandbox cluster. A bare `helm lint .` fails,
because there is no `values.yaml` to fall back on.

> The chart must be published to the chart registry by CI before FluxCD can reconcile it. Pushing
> chart source to git is not enough.

## License

[Elastic License 2.0](./LICENSE) — source-available; not OSI open source.
