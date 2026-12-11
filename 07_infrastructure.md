# Infrastructure

This page maps the infrastructure behind a Nuvolos Trusted Research Environment (TRE): the control plane, the workload and data planes, identity and ingress, sessions, airlocks, audit, deployment and operations. It is written for infrastructure operators, security architects, auditors and technical project owners. It is a description of how the system is put together, not a promise that every control is available in every deployment.

## 1. Status and how to read this page

The code pins are backend `nv-backend-tre` at `2cd1210`, frontend `nv-frontend-tre` at `28095ac`, and this documentation worktree at `535026c`. The backend pin is the authority for every infrastructure claim below. The existing design documents `tre_protectedness_role_grid.md`, `tre_airlock_operations.md` and `tre_compute_jobs_system_map.md` predate the last fixes and are stale in places; do not use them as the source for this page.

A code-level capability and a deployment-level claim are different things. A component can be present and wired in source and still be unavailable because a config switch is off, a PVC is missing, or the deployment's evidence has not been signed. The verdict page and the machine-readable `tre.deployment-limits/v1` profile are the deployment's statements; this page explains what those statements are describing.

### Labels used on this page

| Label | Meaning |
| :--- | :--- |
| **Current** | Code exists at `2cd1210`, is wired into a running path, and has no deployment switch that makes it unavailable by default. |
| **Current (gated)** | Code is shipped and wired, but a deployment switch, an evidence gate, or a required attestation makes it unavailable until the deployment enables or records it. |
| **Partial** | One path is enforced and a named remainder is not. The remainder is stated, not implied. |
| **Target** | Design only. There is no enforcing code at this pin. Do not cite it as delivered. |
| **Not in release** | The schema, route or policy refuses the capability. This is stronger than Target: an attempt fails closed. |

A **Current** label is a code claim. It does not mean the deployment has signed evidence for the control, and it does not override the verdict page's `not proven` state. Where this page says "the deployment must record", the deployment has an obligation that the shipped code deliberately does not satisfy on its own.

### Scope

In scope: the shared parent cluster, optional tenant clusters, the control plane, storage and data planes, compute placement, edge and network, session delivery, airlocks, audit and evidence, and the deployment switches that change availability.

Out of scope: commercial terms, legal sufficiency, organisation policy, and individual project configuration. Those are covered in [02_for_project_teams.md](02_for_project_teams.md) and [04_for_compliance_and_legal.md](04_for_compliance_and_legal.md). Roles, capabilities and the protection-level matrix are in [06_role_system.md](06_role_system.md). Vocabulary is defined in [05_glossary.md](05_glossary.md); this page uses those definitions.

### Release position in one paragraph

Open (L0) and Controlled (L1) are offered. Locked (L2), Enhanced (L3), researcher batch mode, contained reviewer sessions and L2/L3 dual control are not in this release. The batch job contract exists in code but batch **submission and mint** are gated by `COMPUTE_JOBS_ENABLED=false`; the job contract, `/v1/jobs`, executor, airlock kinds, output/log staging and the read/list/cancel/receipt/log/pool-inventory routes are shipped, so "batch is absent" is the wrong statement and "batch is available" is also wrong. Import intake is evidence-only: no quarantine, check engine, publication or read-only mount runs. Controlled sessions are not internet-blocked by default. The committed egress verdict snapshot is all `OPEN` with `claim_status=pending_signoff` and no signoffs, so agent placement refuses `profile_not_available` even though the placement code exists.

## 2. Topology and plane vocabulary

A deployment has two kinds of Kubernetes control plane. The **parent** cluster is the TRE control plane: it runs the APIs, workers, informer, audit jobs and, unless the space resolves to a tenant, the session and Job workloads. A **tenant** cluster is a separate control plane with its own API server, go-informer, `nv-apps` namespace and storage classes. The parent reaches it through a stored kubeconfig. Parent and tenant are not namespaces of one cluster.

```mermaid
flowchart TB
  subgraph U["Users and automation"]
    B["Browser or desktop"]
    C["CLI or API client"]
    A["Agent principal<br/>agt- key"]
  end

  subgraph E["Edge — parent deployment"]
    GW["Envoy Gateway HTTPRoute<br/>Coraza WAF failOpen=false<br/>local rate limit"]
    TRT["TUS HTTPRoute (optional)"]
  end

  subgraph P["Parent cluster — TRE control plane"]
    API["nv-backend-api<br/>private /v1 :5000"]
    PUB["nv-public-api"]
    WK["Celery workers<br/>critical · normal · low<br/>docker_export · tus_finalizer"]
    RB[("Redis broker")]
    RS[("Redis store")]
    PG[("PostgreSQL<br/>app schema + audit.audit_event")]
    INF["go-informer<br/>Deployments · Pods · Nodes<br/>Jobs · Services"]
    CR["Audit verify 02:17<br/>Audit export 02:30 (suspended)"]
    TUS["TUS receiver/finalizer<br/>(optional)"]
  end

  subgraph D["Data planes"]
    FS["CephFS instance subvolumes"]
    SNP["Ceph + Snowflake snapshots"]
    BKP["Restic backups<br/>Azure Blob or S3"]
    BLK["Bulk storage<br/>Azure Files · Ceph RGW S3 · CephFS-EC"]
    STG["Staging<br/>TUS · job output/log · airlock"]
    LOG["Session logs<br/>Fluent Bit / OpenSearch"]
    EXT["External store<br/>tenant S3 · Snowflake external · recipient"]
  end

  subgraph WL["Workloads"]
    SES["Session Deployment + Service + NetworkPolicy<br/>application + x-sidecar"]
    JOB["batch/v1 Job<br/>restricted profile (gated)"]
  end

  subgraph T["Tenant cluster — separate control plane"]
    TAPI["Tenant API + go-informer"]
    TWL["Tenant nv-apps<br/>sessions and jobs"]
    TST["CephFS / S3 CSI"]
  end

  subgraph AIR["Airlock boundary"]
    DOOR["Public door<br/>GET/HEAD single-use capability URL"]
    RCP["Named recipient"]
  end

  B --> GW
  C --> GW
  A --> GW
  GW --> API
  GW --> PUB
  TRT --> TUS
  API --> PG
  API --> RB
  API --> RS
  API --> WK
  WK --> PG
  INF --> API
  API --> SES
  API --> JOB
  API --> TAPI
  TAPI --> TWL
  TST --> TWL
  WK --> FS
  WK --> SNP
  WK --> BKP
  WK --> BLK
  API --> STG
  WK --> STG
  SES --> FS
  SES --> BLK
  SES --> LOG
  JOB --> STG
  API --> EXT
  API --> DOOR
  STG --> DOOR
  DOOR --> RCP
  CR --> PG
```

The gateway lives in `envoy-gateway-system`; workloads live in `nv-apps` on the parent or the tenant; the session log store is `nv-logging`; the backend release namespace is chart-configurable and is typically `nuvolos`. The Helm render is not the whole deployment: PostgreSQL, Ceph, object storage, DNS, certificates, Envoy Gateway, OpenSearch and tenant control planes are external prerequisites. See `charts/nv-backend`, `charts/nv-backend-init`, `charts/nv-public` and `charts/nv-apps`.

The **workload/egress boundary** is the line around a session or Job pod. The platform's governed byte-returning surfaces are the session application, reached only through its sidecar and the platform proxy, and the airlock door. That statement is not a claim that no other bytes can leave: the baseline session NetworkPolicy permits public egress, and screenshots, retyping and browser-owned channels remain. A governed surface is a surface the platform can gate and record; it is not a complete containment boundary.

### Plane vocabulary

| Term | Meaning on this page |
| :--- | :--- |
| **Control plane** | The layer that configures and enforces access, protection levels, requests and records. It is the parent API, workers, database, informer and audit jobs. It is separate from the workloads it governs. |
| **Data plane** | A distinct place where data can sit. Eight planes have enforced close-out disposition rows: `instance_files`, `tables`, `bulk_storage`, `snapshots`, `backups`, `external_store`, `logs`, `staging` (`app/model/tre_closeout_disposition.py:13-34`). |
| **Workload plane** | The pods, Deployments, Services and Jobs that run application or analysis code, in `nv-apps` on the parent or a tenant. |
| **Edge** | Envoy Gateway, its HTTPRoutes, the Coraza WAF, local rate limits and TLS termination. |
| **Cluster class** | An infrastructure enforcement and evidence scope such as `serverscom_parent`, `azure_vmss_burst`, `kamaji_tenant` or `azure_aks`. Classes are frozen in `app/core/tre/roster.py:24-45`. |
| **Deployment** | A specific combination of infrastructure, configuration and operating entity. Evidence claims are per deployment, and infrastructure-dependent controls are never assumed equal across deployments. |
| **Tenant** | The deployment-defined isolation and account scope used for per-tenant enforcement, audit views and notices. It is not assumed to be one organisation or one tenant cluster. |
| **Egress** | Data leaving a project. The airlock governs the enumerated file routes; other network and session paths have their own controls, which are weaker today. |
| **Staging** | A restricted intermediate area: TUS upload staging, job output and log staging, airlock content and manifests. It is not the instance filesystem. |

## 3. Tenant, organisation, space and instance

The platform hierarchy is not the same as the infrastructure hierarchy. The database records organisations, resource pools, spaces and instances; the infrastructure records tenants, clusters, node pools and namespaces. The two meet through the resource pool.

| Level | What it is | Source of truth | Infrastructure consequence |
| :--- | :--- | :--- | :--- |
| **Tenant** | Billing and identity container with `TenantRole` (`MANAGER`, `MEMBER`) and an optional `data_retention_period`. | `app/model/tenant.py:15-80`; `app/core/tenant.py:59-70` | A tenant is not an organisation foreign key. Organisations attach to a tenant through resource pools (`ResourcePool.tntid`). `data_retention_period` has no reader, so it is not an enforced retention control. |
| **Organisation** | Customer and administration container: organisation roles, billing, space and resource-pool mapping. | `app/model/org.py:7-80` | Organisation roles are administrative labels, not TRE data grants. Audit reads are per organisation in this release, never a cross-tenant union. |
| **Resource pool** | Account and wallet tree plus space and dataset mappings; owns node pools and budgets. | `app/model/resource_pool.py:117-274,390-470` | The nearest ACCOUNT pool in the space's chain supplies the tenant cluster and the allowed node pools (`app/core/space_placement.py:31-58`). |
| **Space** | One TRE project or one dataset space. Carries `tier` (`open` or `controlled` only). | `app/model/space.py:120-130,188-260,350-355` | The tier applies to every instance, workload and data path in the space. The database CHECK `tier IN ('open','controlled')` is authoritative. |
| **Instance** | Work area inside a space; files and applications. | `app/model/instance.py:21-150` | An instance is not a security boundary. Instance roles narrow UI capability; they do not replace or widen the space tier gate. |

**Dataset spaces** are `SpaceType.VENDOR`; they are curated data assets, not working environments (`app/model/space.py:17-39`). A TRE project is one space.

**Placement facts live on the space**, not on the node pool: `cluster_class`, `preflight` (the last passing report) and `pinned_nodepool` (`app/model/space.py:247-280`). The only writer is `app/core/space_placement.py:1-20`. A Controlled start resolves the class from the node pool and tenant record, probes storage, network and admission, and records the passing report (`app/core/admission.py:357-442`). A pinned pool that is not the requested pool refuses `node_pool_not_allowed` in the start path. There is no per-space record of individually approved GPU pools; that is a target-state control.

## 4. Control plane

The parent control plane is a Flask application behind Envoy Gateway, a Celery worker fleet, two Redis deployments, an external PostgreSQL database, a Go informer, optional TUS components, and two audit CronJobs. Workloads are created in `nv-apps` or a tenant cluster; the control plane does not run user code in its own pods.

| Component | Runtime and placement | Responsibility | Status | Anchor |
| :--- | :--- | :--- | :--- | :--- |
| Private API | `nv-backend-api`, gunicorn `:5000` | All authenticated application and TRE routes; `/v1/*` private surfaces | Current | `app/__init__.py:505-579,1704-1721`; `charts/nv-backend/templates/api-deployment.yaml` |
| Public API | `nv-public-api`, same image | Public unauthenticated or bearer surfaces; no private `/v1` | Current | `charts/nv-public/templates/deployment.yaml` |
| Celery workers | Five queues: `critical`, `normal`, `low`, `docker_export`, `tus_finalizer` | Asynchronous deletes, snapshots and restic, TUS finalisation, sweeps, notifications | Current | `app/__init__.py:820-932`; `charts/nv-backend/charts/nv-backend-workers/values.yaml:95-138` |
| Redis broker | `nv-redis-server`, one replica by default | Celery broker and result backend; Flask-Limiter storage | Current; single point of failure | `charts/nv-backend-init/templates/redis-deployment.yaml`; `app/__init__.py:620-640,1487-1520` |
| Redis store | `nv-redis-store`, one replica, append-only | Caches, leases, dedupe and idempotency, rate counters, informer event versions | Current; single point of failure | `charts/nv-backend-init/templates/redis-store-deployment.yaml`; `app/core/utils.py:1436-1446` |
| PostgreSQL | External dependency | Single source of truth for application state, projects, runs, airlock rows and audit | Current; HA topology is a deployment concern and is absent from the charts | `app/model/audit.py:1-130`; `app/core/audit_chain.py:1-40` |
| go-informer | Deployment `:6000` in `nv-apps` | Caches Deployments, Pods, Nodes, Jobs and Services; pushes deployment, pod and node metadata to `/internal/informer/*`; Services and Secrets stay cache-only; tenant copies send `X-Tenant-Cluster` | Current | `go-informer/main.go:46-49,684-745`; `charts/nv-backend-init/templates/go-informer-deployment.yaml` |
| Job observe lane | `/internal/informer/jobs/observe` | The only ingestion route for run Jobs and pods; binds events to attempt, Job UID and tenant; authenticates and parses, then delegates application to `observe_apply` rather than holding a second state machine | Current | `app/controller/job_observe_controller.py:1-100`; `app/core/runs/observe_apply.py:1052-1100`; `go-informer/jobs.go:1-120` |
| TUS receiver | Optional dedicated pods plus an RWX staging PVC | Resumable upload into a restricted staging volume; the backend authorises each request | Current (gated); disabled by default | `tus_receiver.py:1-40`; `charts/nv-backend/templates/tus-receiver.yaml`; `charts/nv-backend/values.yaml:39-90` |
| TUS finalizer | Celery `tus_finalizer` queue or a dedicated Deployment | Copies staging bytes into instance storage after authorisation, with a bounded drain and lease | Current | `app/core/tus_finalizer.py:1-80`; `charts/nv-backend/values.yaml:68-90` |
| Audit verifier | CronJob `nv-audit-verify` at 02:17 UTC | Recomputes chains and records the verdict | Current; enabled by default | `charts/nv-backend/values.yaml:236-246`; `charts/nv-backend/templates/audit-verify-cronjob.yaml` |
| Audit export | CronJob `audit-postgres-export` at 02:30 UTC | JSONL plus GPG to a platform bucket, customer S3 or pull-only | Current (gated); suspended by default | `charts/nv-backend/values.yaml:247-264`; `charts/nv-backend/templates/audit-export-cronjob.yaml` |
| Periodic sweeps | `POST /internal/sweeps/<key>` or CLI | Airlock reaper, queue metrics, clipboard audit, stuck runs, job reconcile, tier drift, run release drain, admission-bypass expiry, secret deletes | Current; the scheduler is external to this repository | `app/core/tre/sweeps.py:62-262`; `app/controller/airlock_controller.py:4544-4569` |

### 4.1 API split

The private API carries the authenticated product and every TRE route, including `/v1/*`. The public API is built from the same image and serves the public surfaces that do not require a private session. The split is enforced by the deployment and the application's route categories, not by separate code paths. Authentication categories are attached when a route is registered: public, JWT, JWT with an existing user, personal API key, agent API key, and the private API-key-or-JWT union (`app/__init__.py:505-579`). A route's category is the first gate; the route's own authorisation is the second.

### 4.2 Workers and queues

Celery uses five queue names with the release id appended (`app/__init__.py:820-865`). Default worker replicas are one `critical`, one `normal`, two `low`, one `docker_export` and no dedicated TUS worker unless the finalizer Deployment is enabled (`charts/nv-backend/charts/nv-backend-workers/values.yaml:95-138`). API, public API and worker replicas are configurable. The shipped defaults are sized for a deployment, not for a benchmark; capacity planning must not read a default replica count as a guarantee.

### 4.3 Redis behaviour that changes failure analysis

- Flask-Limiter uses the Celery broker and has `in_memory_fallback_enabled=True` (`app/__init__.py:1487-1520`). A Redis outage degrades rate limits to per-process memory rather than failing every request. That is a degradation, not an equivalence: limits become local and approximate.
- Agent-key cache entries last at most `AGENT_KEY_CACHE_TTL_SECONDS=60` (`app/core/agent_credentials.py:1-35`; `flask_default_variables.yaml:20-25`). The database is authoritative on every miss, and a failed eviction can leave a revoked key accepted for at most that bound.
- Airlock re-issue and probe guards deliberately **fail open** on Redis errors, so a cache outage cannot deny a valid release link (`app/core/airlock/door.py:883-900`; `app/core/airlock/errors.py:1-20`). The release invariants are re-checked from the database at redemption, but a re-issue rate limit is not a database invariant.
- Restic-migration claims **fail closed**: no claim means no migration (`app/core/redis_locks/restic_migration.py:1-60`).

### 4.4 Informer contract and observation

The informer watches `Deployments`, `Pods`, `Nodes`, `Jobs` and `Services`. Only deployments, pods and nodes have ordinary backend ingest routes; `Services` and `Secrets` are cache-only for HTTP query endpoints and have no ingest route. `Secrets` are watched only when the separate `watchSecrets` grant is on; tenant job informers set `watchSecrets=false` and `INFORMER_DISABLE_SECRETS=true` (`go-informer/main.go:698-722`; `charts/nv-backend-init/values.yaml:55-62`). Ordinary ingest routes are `/internal/informer/deployments|pods|nodes` (`go-informer/main.go:46-49`). The job lane is separate: it observes only Jobs and pods carrying `nv-run-id` and posts sanitised Job views and pod events to `/internal/informer/jobs/observe` (`go-informer/jobs.go:1-70`).

Run and Job observation is **pull-based** at the executor. Informer pushes are acceleration and health evidence, not the only terminal detector. The adapter reads the Job directly, and the reconcile sweep is the fallback (`app/core/runs/executors.py:495-520,1011-1020`; `app/core/runs/job_reconcile.py:1-30`). This is why an informer outage does not immediately turn a live Job into a lost one, and why a cluster outage is not treated as "Job gone".

### 4.5 Scheduler and sweeps

There is no chart CronJob for the general sweep registry. A deployment supplies the scheduler that calls `POST /internal/sweeps/<key>` or the CLI, and monitors its staleness. The registry includes the airlock reaper, queue metrics, clipboard audit ingestion, stuck runs, job reconciliation, tier drift, run release drain, admission-bypass expiry and secret deletes (`app/core/tre/sweeps.py:62-262`). An unscheduled sweep is not a failed sweep; it is an operational gap, and it can delay reconciliations that the rest of this page assumes.

## 5. Data planes

Eight data planes have an enforced close-out disposition row (`app/model/tre_closeout_disposition.py:13-34`). A project becomes `Closed` only when all eight rows exist and pass the close-out checks. Other places where data can sit are real, but they do not get a ninth or tenth disposition row; they map onto these eight or are explicitly ephemeral.

| Plane | Implementation | Enforcement and lifecycle | Residual and gap | State | Anchors |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Instance files** | CephFS subvolume per instance (`instance-<iid>`), mounted as the instance PVC; Azure Files path is legacy. `URIFile` exposes `nvf://`; `ResticFile` exposes `rsf://` for off-filesystem snapshots. Areas include FILES, home, lib and Application. | The space tier and project state gate file mutation and start under `assert_protected_work_allowed`; direct export surfaces refuse at Controlled. `snapshot_home=false` excludes `home/<uid>` from product backup by default. | Application scratch is not this plane. Deleting a file does not delete snapshots or backups. Personal-area snapshot coverage is deployment opt-in. | Current (Partial coverage) | `app/core/instance.py:172-190,876-1130`; `app/core/fs/urifile.py:1-80`; `app/core/fs/resticfile.py:1-80` |
| **Tables** | Snowflake database and schema cloned per snapshot (zero-copy); `Table` and `Column` metadata mirror; `Query` and `QueryCloudResult` for query jobs and unload. External tables are flagged `is_external`. | The snapshot clone is part of `create_snapshot` when `has_tables`; table metadata is rescanned against Snowflake; query execution is instance- and space-role-gated. | Snowflake is an external SaaS control plane: encryption, key custody and retention are provider-side and outside the application's evidence. External tables are a customer-owned copy path. | Current; custody partial | `app/core/snapshot.py:1100-1135,4470-4540,4556-4660`; `app/model/table.py:1-60`; `app/model/query.py:1-100` |
| **Bulk storage** | AFS: Azure Files, Ceph RGW S3 mounted through FUSE, or CephFS-EC; `AzureFileStorage`, `AFS_RP_Link` and `AFSMount` (`read_only`). Tenant clusters use a per-credential `csi-s3` StorageClass with `Retain`. | Mounts are space- and application-scoped; `force_read_only` and `read_only` exist; tenant S3 credentials are per cluster and validated. | Bulk storage is not automatically part of a project snapshot; close-out records its disposition separately. A read-only mount is a mount property, not a content-approval record. | Current | `app/model/large_file_storage.py:1-335`; `app/core/tenant_cluster_lfs.py:1-120`; `app/core/tenant_cluster_s3.py:1-120` |
| **Snapshots** | `Snapshot` row plus a Ceph subvolume snapshot and/or a Snowflake table clone; `snapshot_type` is DEVELOPMENT, DETAILED, QUICK, AUTO, ARCHIVE or RESTED. TUS can upload a snapshot. | Snapshot creation is allowed at both tiers and is not a cross-space transfer. Product backup and restore exclude personal home by default. | A snapshot is an internal copy; it is not an import, a publication or a read-only dataset mount. Snapshot download and distribution surfaces are refused at Controlled by the export gate. | Current | `app/model/snapshot.py:1-110`; `app/core/instance.py:1100-1135`; `app/core/snapshot.py:725-780,2220-2280`; `app/core/export_surfaces.v1.json` |
| **Backups** | Restic repositories per instance; Azure Blob (`AZURE_WE_BACKUP`, `AZURE_WE_RESTING`) or S3 (`S3_BACKUP`, `S3_RESTING`). S3 targets use a per-organisation Restic encryption Secret; Azure targets use the deployment's connection-string credentials and carry no per-repository secret. | Restic migration status blocks delete, snapshot and start while `MIGRATING`; backup and restore run as Celery or Kubernetes work. Application database backup retention is stated as 30 days. | Provider-side copies and restic retention determine the real residual window. The per-organisation key is platform-held; there is no customer-managed key option. | Current; custody partial | `app/model/restic_backup_storage.py:1-80`; `app/core/restic.py:40-100,589-690`; `flask_default_variables.yaml:631-633` |
| **Staging** | TUS staging volume (`/tus-staging`, never the backend's broad CephFS tree); `JOB_OUTPUT_STAGING_ROOT` for immutable `0444` copies that the Job never mounts; `JOB_LOG_STAGING_ROOT` for approved log ranges; airlock content and manifests. | The TUS receiver authorises each request against the backend; job output settlement hashes and copies bytes, then seals a manifest; the Job's writable view excludes the staging root. | The output manifest is the requester's selected set, not a census of the staging area (`coverage_basis=owner_approved_subset`); an unselected staged file is neither manifested nor released. No purge job exists for airlock or import rows. | Current; retention gap | `tus_isolation.py:1-40`; `app/core/runs/job_outputs.py:1-70`; `app/core/runs/job_logs.py:1-60` |
| **Logs** | Session stdout and stderr go to the cluster log pipeline (Fluent Bit and OpenSearch; queried through `GET /sessions/<id>/container/<name>/logs`). Job logs are collected into `job_log_segment` on a PVC with a 30-day default and materialised only for approved ranges. | Session logs are readable by the starter, or by project members for a shared session. Job logs have `live_process`, `airlock_only`, `none` or `not_member` access and require a `job_log` airlock decision for export. | Session logs can contain sensitive data and their retention is an external log-store setting. Job-log segments are tombstoned after retention. Logs are a close-out plane but not an egress-controlled plane for session output. | Current (Partial) | `app/core/session.py:185-280,409-430`; `app/core/runs/job_logs.py:1-60,876-940` |
| **External store** | Tenant-cluster S3 credentials and `csi-s3` volumes; Snowflake external tables and stages; a customer S3 audit-export destination; airlock delivery to a declared recipient. Controlled sessions' default network policy still permits internet egress. | The `external_store` disposition must name the external copy unless it is `not_present`. Cross-space transfer into Controlled and copy-out of Controlled are refused before an import or export decision; direct export surfaces refuse at Controlled. | There is no control over what an external recipient or model provider does with delivered bytes, and no revocation of a delivered copy. A session can exfiltrate through the open egress path. | Current (Partial) | `app/model/tre_closeout_disposition.py:18-30`; `charts/nv-apps/templates/network_policy.yaml:1-40`; `app/core/export_gate.py:1-20,63-150` |

### 5.1 Mapping the wider data-plane vocabulary

[01_start_here.md](01_start_here.md) names instance files, tables, bulk storage, customer-owned storage, snapshots, backups, compute-side scratch, logs, staging and AI artefacts. Those are places data can sit, not ten disposition rows. The mapping is:

| Named surface | Close-out row | Why |
| :--- | :--- | :--- |
| Customer-owned storage | `external_store` | The external copy is named in the row unless the disposition is `not_present`. |
| Compute-side scratch | None | `emptyDir` inside a session or Job has no persistent identity. Session scratch dies with the pod; Job scratch is separate from the immutable output staging root. It is not recoverable and not evidenced, so it must not be implied to be covered by a plane row. |
| AI artefacts | `instance_files`, `logs` or `staging` | A model, weights, notebook output, prompt or response is a file in an instance area, a Job output, or a log. There is no AI artefact store, catalogue or policy engine at this pin. |

Only the eight close-out planes have disposition rows. "Each plane is covered or refused" is a statement about those eight rows plus the gates around them, not a count of ten.

### 5.2 Key custody

Current custody is mixed and must not be described as per-plane encryption:

- Selected token and secret columns use application-level AES-GCM (`app/core/encrypted_columns.py:1-45`).
- S3 restic repositories use a per-organisation encryption Secret in Kubernetes; Azure backup targets use the deployment's connection-string credentials.
- Audit exports are GPG-encrypted for the configured recipients.
- Underlying Ceph, S3 and Azure storage encryption is a deployment claim, not source evidence. There is no in-product per-plane encryption control or customer-managed key control. `master_encryption` is `target_model` in `tre.deployment-limits/v1` (`app/core/tre/deployment_limits.py:52-155`).

### 5.3 Retention

Retention is a set of separate statements, not one project setting:

- Audit rows are append-only and indefinite unless `AUDIT_RETENTION_DAYS_BY_CLASS` states a period; a stated period is not enforced by a prune job (`app/core/tre/retention.py:1-140`; `flask_default_variables.yaml:630-633`).
- The application database backup is 30 days by default.
- Job-log segments default to 30 days; TUS staging is retained for 24 hours by default for completed batches.
- There is no purge job for airlock requests, decision events, reports, door links or import rows. The 30-day airlock long-stop moves a request to `expired`; it does not delete rows.
- The tenant `data_retention_period` field has no reader.
- Session-log retention belongs to the external OpenSearch deployment, not to this application.

## 6. Compute and placement

A **session** is one running application: a Deployment, a Service and an optional NetworkPolicy in `nv-apps` or a tenant `nv-apps`. An `ApplicationSession` row records start, stop, node pool, NCU, worker node and stop reason (`app/model/application.py:227-390`; `app/core/spawner.py:1371-1520,1950-2010`).

A **run** is the governed agent or automation record. `/v1/runs` uses five gates: pause, matrix, tier, cap and placement (`app/core/runs/service.py:92`). `K8S_JOB` mints a `batch/v1` Job, and the run contract spans seven tables (`app/model/run.py:31-436`; `app/core/runs/executors.py:757-1035`).

A **compute job** is the same run record with a job contract and six gates: pause, matrix, tier, pool, placement and cap (`app/core/runs/job_service.py:1-80`). It is served by `/v1/jobs` for agents and `/orgs/<oid>/jobs` for humans, with pool inventory at `/resource_pools/<rpid>/jobs` (`app/controller/api/jobs_v1.py:1-208`; `app/controller/jobs_controller.py:1-386`).

### 6.1 Cluster classes

Cluster classes are frozen in `app/core/tre/roster.py:24-45` and are the unit of infrastructure evidence. The committed roster has six roster entries across four cluster classes:

| Class id | Cluster class | Environment | Position in this tree |
| :--- | :--- | :--- | :--- |
| `C1_serverscom_parent_prod` | `serverscom_parent` | production | The deployment baseline names cluster class `serverscom_parent`; this is its production roster entry (`app/core/tre/placement/control-baseline.json:1-9`). |
| `C2_serverscom_parent_staging` | `serverscom_parent` | staging | Roster entry. |
| `C3_azure_vmss_burst_staging` | `azure_vmss_burst` | staging | Roster entry. |
| `C3_azure_vmss_burst_prod` | `azure_vmss_burst` | production | Roster entry; burst capacity is periodic. |
| `C4_kamaji_tenant_sim` | `kamaji_tenant` | sim_tenant | The only tenant-class entry. Bootstrap is external. |
| `C5_azure_aks` | `azure_aks` | unknown | The escalation notes the installer AKS context is absent. |

There is **no production dedicated-tenant roster class**. A dedicated tenant cluster can be provisioned, but the verdict page cannot show signed production-tenant evidence until a production `kamaji_tenant` class is added and proven (`app/core/tre/roster.py:24-45`; `app/core/tre/egress_verdicts.json`).

### 6.2 Node pools and placement

`NodePool` is account-owned, optionally tenant-linked (`tcid`), with region, cloud, architecture, limits and a `short_id` (`app/model/node_pool.py:39-140`). Space placement resolves the nearest ACCOUNT pool's tenant cluster and allowed pools (`app/core/space_placement.py:31-58`). Visibility and overrides are enforced at start and in the size list (`app/core/node_pool_visibility.py`; `app/core/resource_pool_hierarchy.py`). A per-subtree node-pool disable is enforced at start and in the size list.

A caller cannot name a cluster class for a job. The target is resolved and frozen server-side: the `COMPUTE_JOB` pool, node pool, pricing and placement verdict (`app/core/runs/job_target.py:1-80`). A tenant-class run without `tenant_tcid` or a namespace fails `run_tenant_unresolved` before any Secret or Job (`app/core/runs/dispatch.py:163-175`).

### 6.3 The job lane: shipped, gated and blocked

The accurate label is **Current (gated)** for submit and mint, not "planned". The job lane exists in code and tests. `COMPUTE_JOBS_ENABLED` defaults to `false` and gates submit/mint only; reads, cancel, receipts, logs and pool inventory remain live (`app/core/runs/job_service.py:834-840`; `flask_default_variables.yaml:745`). The deployment profile reports `batch_mode = not_in_release` (`app/core/tre/deployment_limits.py:116-124`).

Shipped pieces:

- Job spec validation, mounts, secrets, target freezing, budget estimate and the six gates (`app/core/runs/job_spec.py`, `app/core/runs/job_mounts.py`, `app/core/runs/job_secrets.py`, `job_target.py`, `app/core/runs/job_service.py`).
- A `batch/v1` Job builder with one job identity for both tiers, a restricted profile, non-root and read-only root filesystem, no service-account token, GPU allow-set, deadlines and NetworkPolicy (`app/core/spawners/restricted_job.py:1518-2472`; `charts/nv-apps/templates/job_profile.yaml`).
- A pool-cap queue: an over-cap submit stays `MINTED` with no dispatch intent; a bounded post-commit drain releases it. Slots are 1 per single-node job, `topology.nodes` for multinode and `topology.parallelism` for arrays (`app/core/runs/job_queue.py:1-120`).
- Terminal output settlement into an immutable staging root, a `tre.output-manifest` and an auto-opened `job_output` airlock; job-log collection with secret scanning and an approved-range `job_log` airlock (`app/core/runs/job_outputs.py:1-70`; `app/core/runs/job_logs.py:1-60`).
- Airlock kinds `job_output`, `job_log`, `job_input` and `secret_request` (`app/core/airlock/kinds.py:1-115`).

What blocks it in practice:

1. The feature switch is off and gates submit/mint. Enabling it requires job output and log PVCs and roots, and every tenant's `jobs_ready` proof (`charts/nv-backend/values.yaml:197-233`).
2. The committed egress and profile snapshot has every class and control cell `OPEN`, `claim_status=pending_signoff` and no signoffs (`app/core/tre/egress_verdicts.json`, generated 2026-11-02). Agent placement needs a `PROVEN` class **and** agent eligibility **and** a decided, fresh placement record covering the run and class (`app/core/tre/egress.py:252-260,640-665`; `app/core/runs/placement.py:288-308,510-565`). The committed pilot is `blocked` with `track_record.status=undecided`, and the `placement_record` module is absent from this tree, so `_decided_record` refuses `placement_undecided` even for a `PROVEN` class (`app/core/tre/readiness/pilot.json`).
3. A tenant without the per-tenant `jobs_ready` proof refuses `job_tenant_not_ready` before mint (`app/core/runs/tenant_ready.py:41-75`).
4. Job submission does not call `assert_protected_work_allowed`. When jobs are enabled, a suspended or closed project can still submit a job; the six gates check pause, matrix, tier, pool, placement and cap, but not project state (`app/core/runs/job_service.py:85,828-926`; contrast `app/core/runs/service.py:1386,1422`).

`K8S_JOB` itself is shipped for `/v1/runs` independently of the batch flag. When `COMPUTE_JOBS_ENABLED` is true, `/v1/runs` refuses the legacy `K8S_JOB` executor with `run_executor_use_jobs_api`, and callers must use `/v1/jobs` (`app/core/runs/service.py:1395-1405`). A controlled human session does not need a `PROVEN` egress class because admission checks storage, network, admission and the profile, not egress. A controlled **agent job** does.

### 6.4 Queue mode and capacity limits

`Kueue` is an optional external queue mode. `JOB_POOL_QUEUE_MODE` may return `cap`, `kueue` or `fallback` per pool; `kueue` bypasses the database slot hold. No Kueue controller, LocalQueue, ClusterQueue or workload object is shipped in `app/`, `charts/` or `go-informer/`; only the mode strings and tests exist. The default is `cap`. The database queue is phase-one admission, not a scheduler with preemption or borrowing (`app/core/runs/job_queue.py:1-120`).

`COMPUTE_JOB` per-pool mapping is the only job enablement and is deliberately absent from the organisation default allocation (`app/model/resource_pool.py:20-60`). `JOB_POOL_CONCURRENCY_CAP` is a deployment-wide slot cap. GPU use is constrained by `JOB_GPU_ALLOW_SET` and job admission; the session path uses node pools and account/space switches.

## 7. Identity, authentication, ingress and network

| Layer | Mechanism | Status | Limit | Anchor |
| :--- | :--- | :--- | :--- | :--- |
| Human identity | Auth0/OIDC JWT, RS256 with a JWKS cache; impersonation requires a live sysadmin connection and the break-glass claim path | Current | Sign-in itself is not audited | `app/authentication.py:1-80,580-665`; `app/core/auth0.py` |
| Human API keys | Basic API key hashed in the database, 60-second read-through cache | Current | Revocation can lag by the cache bound | `app/authentication.py`; `flask_default_variables.yaml:21-23` |
| Agent keys | Principal-bound, `agt-` prefix, SHA-256 hash at rest, 30-day maximum TTL, sponsor and scope validation, database authoritative | Current | A failed cache eviction can leave a revoked key accepted for up to 60 seconds | `app/core/agent_credentials.py:1-60` |
| Break-glass | A sysadmin requests and a different sysadmin approves one target connection and one organisation scope (`oid`); the requester and the target cannot approve; ticket, TTL, expiry, notification and audit rows | Partial | Impersonation inherits everything the target can reach; a failed notice is recorded as partial or failed; a contest does not revoke. The code compares the target's complete organisation-membership set to the record's `oid`, so a deployment that equates tenant and organisation must say so | `app/core/break_glass/service.py:413-430,535-577`; `app/core/break_glass/scope.py:70-88`; `app/authentication.py:592-665` |
| Proxy session | Versioned AES-256-GCM `nv_proxy` cookie, HKDF-derived key, 12-hour default TTL, configurable up to the 3-day module ceiling | Current | The cookie is a delivery credential, not a grant | `app/core/cookie.py:1-95`; `flask_default_variables.yaml:691`; `app/controller/proxy_controller.py:366-375` |
| Ingress | Envoy Gateway HTTPRoute, Coraza WAF (`failOpen=false`), local rate limit, separate TUS route | Current | WAF and rate limit are edge controls; they do not replace route authorisation | `charts/nv-backend/values.yaml:26-44`; `charts/nv-backend/templates/ingress.yaml` |
| Tenant ingress | nginx ingress plus Linkerd per the installer | Current per installer | TLS and DNS are external prerequisites | `cluster-component-installer-tre/docs/tenant-cluster-deployment-steps.md` |
| Baseline egress | `app-allowed-inbound-outbound` allows `0.0.0.0/0` except private and metadata CIDRs; pods can reach the public internet, APIs and DNS | Current; **Controlled sessions are not internet-blocked by default** | There is no per-project destination policy in the code; an egress verdict of `OPEN` describes the evidence, not the absence of a policy object | `charts/nv-apps/templates/network_policy.yaml:1-40`; `app/core/tre/egress_ranges.py:1-34` |
| Restricted profile | Permissionless service account `nuvolos-agent-runner`; ValidatingAdmissionPolicy denies privileged, root, hostPath, GPU and unsafe pods; restricted egress allows DNS and API peers only; optional Cilium deny of IMDS | Current (gated) | VAP defaults to `deny`; the class must prove the profile before agent placement passes | `charts/nv-apps/templates/restricted_profile.yaml:1-120`; `charts/nv-apps/templates/cilium_restricted_deny.yaml` |
| Job profile | `nuvolos-job-runner`; VAP requires `nv-profile=job`, `nv-job-tier`, `nv-run-id` and `nv-attempt-id`; no host namespaces; GPU allow-set | Current (gated) with job enablement | The feature switch and class evidence gate it | `charts/nv-apps/templates/job_profile.yaml:1-80` |
| Clipboard | Per-space KasmVNC ConfigMap in the workload namespace; copy-out block or capped, paste block, limit or allow; refused over-cap transfers are written to audit with direction, size and outcome, never content, while allowed transfers have no producer yet | Partial | KasmVNC only; Guacamole and direct web-IDE channels are browser-owned and uncovered. The clipboard audit is not a complete census | `app/core/spawners/kasmvnc_policy.py:190-202,400-530`; `app/core/clipboard_audit.py:1-25`; `doc/tre/session-channels.md` |
| File transfer, download and print | No server-side KasmVNC or Guacamole key; a Controlled start requires a deployment attestation per `channel:control` in `SESSION_CHANNEL_CONTROLS_VERIFIED` | Partial | The default is empty and fails closed; attestation is the only control | `app/core/spawners/kasmvnc_policy.py:45-60,502-530`; `flask_default_variables.yaml:100-123` |

### 7.1 The Controlled-start attestation gate

A Controlled start currently requires all of:

- `KASMVNC_POLICY_VERIFIED_SPIKES` contains all three required tokens: `mount_precedence`, `cut_text_size` and `dlp_schema`; a partial list still refuses;
- the clipboard channel is covered, or explicitly declared uncovered in `KASMVNC_UNCOVERED_CHANNELS`;
- the active channel's file-transfer, download and print controls are each attested as `channel:control` in `SESSION_CHANNEL_CONTROLS_VERIFIED`, where channel is `x_kasmvnc`, `guac_web` or `direct_web` and control is `file_transfer`, `download` or `print`; every control for that channel is required.

Unknown tokens raise, and a value of `true` or a partial list still refuses. The defaults are empty, so the start is refused with `kasmvnc_policy_unverified` (`app/core/spawners/kasmvnc_policy.py:78-80,150-187,424-460,502-530`; `flask_default_variables.yaml:90-123`). This is deliberate fail-closed behaviour, not a broken path. A deployment must record these exact attestations before Controlled sessions are available; until then, the code refuses rather than silently shipping an unattested session.

### 7.2 Network truth

The default session NetworkPolicy selects `app: dh-user-container` and, when the restricted profile is enabled, excludes `nv-profile=restricted`; it allows ingress from the ingress controller and Envoy, and egress to the public internet except private and metadata ranges, plus the APIs (`charts/nv-apps/templates/network_policy.yaml:1-40`). The restricted policy is a different object selected by `nv-profile=restricted`; it denies all ingress and allows DNS plus the API peers on ports 80 and 5000 (`charts/nv-apps/templates/network_policy.yaml:1-90`). The restricted selectors are fail-open by themselves; the fail-closed signal is the VAP, whose default is `deny`.

Two consequences follow, and both must appear in any project-level statement:

1. **Controlled does not imply default-deny egress.** The baseline policy permits public egress. An approved-destination list is target-state; no per-project destination policy object exists.
2. **The network does not mediate AI model calls.** An external model endpoint is ordinary egress. There is no model catalogue, endpoint allowlist, prompt or response store, or AI artefact registry at this pin. Only the ordinary file, airlock and job controls apply.

## 8. Interactive sessions and sidecars

A Controlled application is not served directly to the user's browser. The session workload runs the application and a named, unprivileged sidecar in the same pod. The application listens only inside the workload; the sidecar is the only server-side control point and the only part of the workload the user reaches through the platform proxy. The spawner creates the Deployment, the Service and, where required, the NetworkPolicy (`app/core/spawner.py:1371-1520,1950-2010`). The `x-sidecar` name is significant in the start path: the sidecar is the only server-side control point (`app/core/spawner.py:518-523`).

Session delivery works in four steps:

1. The application runs in its own container. Applications that cannot run behind a sidecar are not offered at Controlled, unless the deployment records an exception on the verdict page.
2. A named sidecar renders web applications in an isolated browser and desktop applications in a desktop session. KasmVNC is the covered channel; Guacamole and direct web-IDE iframes are listed as uncovered because the browser owns the clipboard.
3. The sidecar streams the screen through the ingress and proxy. The proxy cookie is minted by the backend (`app/core/cookie.py:1-95`); the application address is not exposed.
4. On covered channels, clipboard and transfer attempts are checked against the per-space KasmVNC policy. Refused over-cap transfers are written to the audit trail with direction, size and outcome, never content; allowed transfers have no audit producer yet, so the trail is not a complete census.

Stopping a session is a separate path from starting it: user action, operator action, inactivity, budget or close-out calls `stop_app_session`, which updates the `ApplicationSession` row and stops the workload. Revoking an organisation role stops that user's Controlled sessions (`app/core/access_revoke.py:1-119`). Revocation is not instantaneous for every derived grant; see the effective access discussion in [04_for_compliance_and_legal.md](04_for_compliance_and_legal.md).

Session stdout and stderr go to the cluster log pipeline and are queryable through the session log route. The starter can read them; for a shared session, project members can. Session logs may contain sensitive data, retention is an external log-store setting, and logs are not the audit trail (`app/core/session.py:185-280,409-430`).

## 9. Import and output airlocks, and custody

The output airlock is the governed route for results leaving a project through enumerated file routes. It is **Current (Partial)**: the decision and release flow is enforced, but the manifest is the requester's selected subset rather than a staging census, release is not project-state gated, and a delivered copy cannot be revoked. The import airlock is the governed inbound record and is evidence-only. They share a vocabulary but not a capability level.

### 9.1 Output: decision and release are separate acts

At `2cd1210` the order is:

1. **Submit.** `POST /airlock/v1/requests` accepts a request only for a Controlled space, from a human author, submitter or sponsor with `SUBMIT_EXPORT`. It freezes a manifest of the selected files with checksums, records `coverage_basis=owner_approved_subset`, sets `state=submitted` and starts the SLA and long-stop clocks (`app/core/airlock/service.py:544-620`).
2. **Source-owner approval.** `POST /airlock/v1/requests/<arid>/owner_approval` is decided by the effective and real `DATA_OWNER`; only a data owner may source-approve an export, while a custodian decides the import. The approval is bound to the request fingerprint and the dataset and version. It is required to release, not to review: detail, claim, reassign and decide work before it exists, and a refusal does not transition the request (`app/core/custody/owner_approval.py:327-397`; `app/controller/custody_controller.py:806-820`; `app/controller/airlock_controller.py:1828-1836`).
3. **Checker claim and review.** The checker queue, claim, reassign and diff routes require an assigned, eligible, human checker and enforce separation of duties. The checker gets a read-only inline content view and records manifest progress (`app/core/airlock/checkers.py:129-230,380-470`; `app/core/airlock/checker_content.py:260-467`).
4. **Checker decision.** `POST .../decide` records canonical `approve`, `return` or `reject` with frozen reasons and writes `decided`; canonical decisions mint no link. Legacy `decision=release` is accepted as an alias: it records approval and calls the release path in one transaction, and only succeeds if the caller also holds release authority (`app/core/airlock/decide.py:1-10,410-481`; `app/controller/airlock_controller.py:3671-3735`).
5. **Release.** `POST /airlock/v1/requests/<arid>/release` is a separate act. The actor must be the current approving data owner, or a `RELEASE_AUTHORITY` grant with a data-owner basis. The requester never releases. There is no separate per-request L1 release-delegation grant; the authority is the owner's matching approval or a standing data-owner-backed `RELEASE_AUTHORITY` grant. Release re-hashes the manifest and requires manifest completeness and review progress, no content block, no blocking check results, coverage, basis, a current exact-fingerprint owner approval and tier. A required check result of `fail` or `not_performed` blocks release with `check_not_performed`; checks are advisory at submit, not at release. An unreviewed manifest entry refuses with `manifest_incomplete`. It then mints one recipient-bound single-use door link in the same transaction as the release event (`app/core/airlock/decide.py:448-488,516-690`; `app/core/airlock/access.py:150-230`).
6. **Door.** `GET` and `HEAD /airlock/v1/door/<token>` are unauthenticated capability URLs. `HEAD` classifies without spending the link; `GET` atomically claims, commits, then streams. `used_at` and delivery evidence are written only after the stream. The token is hashed at rest and never logged. Redemption re-checks revocation, expiry, tier, owner approval, fingerprint and manifest (`app/core/airlock/door.py:1-100,418-508,588-655`).

The two recent fixes that matter for documentation are the **owner-approval fingerprint** and the **separate release authority**. "The data owner approves the exact request; release is a separate data-owner-backed act" is the correct statement for this release. A checker decision alone does not release content. A deciding checker who also holds an effective data-owner-backed `RELEASE_AUTHORITY` can release unless they are also the source approver; `decider_is_approver` is the current separation-of-duties block (`app/core/custody/owner_approval.py:186-210`; `app/core/airlock/decide.py:415-445`).

Release is **not** project-state gated at this pin. `release_request` re-reads tier, request state, decision, owner approval, manifest, coverage, checks and content, but does not call `assert_protected_work_allowed`. A suspended or closed project is therefore not denied by that gate. Close-out blocks open airlock states (`submitted`, `in_review`, `approved`), not a `decided` request (`app/core/airlock/decide.py:516-635`; `app/core/closeout.py:46-49`). Whether `Closed` must refuse release is a decision still to make and enforce.

### 9.2 Door invariants

- One live link per request, enforced by a partial unique index. The default TTL is 3,600 seconds, capped by the 30-day long-stop. Re-issue is a release-authority act through the same `/release` route with `reissue=true`, inside the 7-day release window; the requester cannot release or re-issue. A fresh link is rate-limited (`flask_default_variables.yaml:29-37`; `app/core/airlock/door.py:540-610`; `app/controller/airlock_controller.py:2820-2880`).
- An external recipient is email-bound; an internal-space recipient is identity-bound. OTP attempts are rate-limited. A valid link is never refused by the probe budget (`app/core/airlock/door.py:169-237,676-700`).
- The door is the only byte-returning endpoint exempt from the Controlled export gate (`app/core/export_gate.py:1-20,63-150`). That exemption is why the door re-checks the manifest and fingerprint at redemption instead of trusting the release event.

### 9.3 Import: evidence-only custody

The import airlock is **Current** only as a custody record:

- `source_kind=platform_snapshot` only: a live, non-development snapshot the space already stores. External upload, URL fetch and object-store attach are refused by schema and policy (`app/model/tre_import_request.py:1-140`; `app/core/custody/imports.py:699-977`).
- A DATA_OWNER or CUSTODIAN who is not the requester decides approve, return or reject. A failure state blocks approval. Approval binds one decision-only dataset version and records the source digest (`app/core/custody/imports.py:989-1036,1128-1395`; `app/core/custody/dataset_versions.py:379`).
- `assert_intake_available` always raises `import_intake_unavailable`. There is no quarantine, check engine, publication or read-only mount (`app/core/custody/imports.py:1408-1418`).
- Expiry is evaluated lazily at decision time; there is no import reaper.

### 9.4 Job airlock kinds

`job_output`, `job_log`, `job_input` and `secret_request` are shipped kind values, with checker kinds `export`, `job_log`, `job_input` and `secret`. `job_output` reuses the output manifest; `job_log` has its own manifest and range rules. `secret_request` has a writer that creates a pending grant and an `airlock_request(direction=import)`; approval flips the grant and mints no door link (`app/core/runs/job_secrets.py:590-640`). `job_input` approval is represented by the decision event itself; no general job-input byte-intake route exists. Job **submit and mint** remain gated by `COMPUTE_JOBS_ENABLED` and the tenant `jobs_ready` proof; reads, cancel, receipts, logs and pool inventory are not gated (`app/core/airlock/kinds.py:1-115`; `app/core/airlock/decide.py:820-900`).

### 9.5 Airlock retention

No purge job exists for airlock requests, decision events, reports, door links or import rows. The 30-day long-stop moves a request to `expired`; it does not delete rows (`app/core/airlock/service.py:280-290`; `app/core/airlock/door.py:396-405`; `doc/tre/airlock-reaper-runbook.md`). The reaper is invoked through the generic sweep route or CLI; no chart CronJob schedules it in this repository. A deployment must supply the scheduler and monitor staleness.

## 10. Audit, evidence and verdict

The audit trail is a literal `audit`-schema table, `audit.audit_event`, append-only by UPDATE, DELETE and TRUNCATE triggers (`app/model/audit.py:1-20`; `migrations/versions/nv2026110201_audit_diary.py`). `record()` is the only writer. A transactional row is hash-chained inside the caller's transaction, and a chain failure rolls the caller back before raising `audit_chain_failed`. An asynchronous row commits on its own session and by default is counted and logged without raising; a caller that opts into `raise_on_failure` receives `audit_async_write_failed` (`app/core/audit.py:1050,1079,1310-1330`). The chain is scoped by `(org_id, region)`, serialised by a transaction-scoped advisory lock and hashed with an unkeyed canonical digest (`app/core/audit_chain.py:1-40,219-228`).

### 10.1 Coverage

Fourteen event classes are documented. Authentication is `NO_WRITER` because sign-in is federated. Data access and egress is `CAPTURE_START` from 2026-12-10; dataset and instance open still have no writer, so "data access" evidence is partial. Clipboard transfer has a writer for refused over-cap transfers only; allowed transfers have no producer yet, so that class is not a complete census. Governance assignments, agreement changes and deletion/close-out have writers from this release; earlier events in those classes are not reconstructable. The remaining classes are `WRITTEN` (`app/core/audit_coverage.py:60-230`; [04_for_compliance_and_legal.md](04_for_compliance_and_legal.md) at the event class table).

A missing row in a no-writer class means "not recorded", not "did not happen". That distinction belongs in any audit statement built from this trail.

### 10.2 Export, signing and retention

- Export runs daily as JSONL plus GPG to a platform bucket, a customer S3 destination or pull-only. Destination configuration is fail-closed; customer credentials live in a generated Secret. A failed delivery raises an alert but is not proof of arrival. The receiver verifies with a pinned script and the live chain head (`doc/tre/audit-export.md`; `app/core/audit_export.py:1-60`; `app/core/audit_package.py`).
- The export CronJob is suspended by default. The tenant has no off-platform copy until a destination, GPG key and enablement are configured (`charts/nv-backend/values.yaml:247-264`).
- Receipts and audit rows are unsigned. The chain is tamper-evident, not tamper-proof: someone who can rewrite rows and recompute the chain can defeat it. GPG protects export transport and at-rest copies, not the live database.
- A receipt is rebuilt from the row, the decision event and the audit row. A disagreement returns one 409, never a partial receipt (`app/core/airlock/receipt.py`).
- `tre.retention-policy/v1` reports the live table as append-only and indefinite unless `AUDIT_RETENTION_DAYS_BY_CLASS` states a period. A stated period is not enforced by a prune job (`app/core/tre/retention.py:1-140`).

### 10.3 Verdict and deployment evidence

The verdict page shows one state per control per cluster class: enforced, not enforced, not proven, not applicable or stale. Missing evidence is `not proven`; old evidence is `stale`. A run-only row is `unverified`, never `enforced`; only a signed snapshot is an `enforced` source (`doc/tre/verdict-page.md:1-60`; `05_glossary.md` at the verdict entry).

The committed snapshot at this pin is the current deployment statement:

- `claim_status = pending_signoff`, `signoffs = []`;
- every class and control cell (`egress`, `restricted_profile`) is `OPEN`;
- generated 2026-11-02.

Source: `app/core/tre/egress_verdicts.json`. The readiness pilot is `blocked`, `track_record.status=undecided`, with no signoffs (`app/core/tre/readiness/pilot.json`; `doc/tre/readiness/README.md`). This is why claims on this page say "per deployment" and why the verdict page is not green. The absence of signoffs is itself evidence: agent placement keeps refusing until the class is `PROVEN` and a decided, fresh placement record covers the run. Because the committed pilot is blocked with `track_record.status=undecided`, the placement gate refuses `placement_undecided` even for a class whose egress evidence is `PROVEN` (`app/core/runs/placement.py:288-308,510-565`; `app/core/tre/readiness/pilot.json`).

## 11. Deployment and operations

### 11.1 Charts and namespaces

| Chart | What it runs |
| :--- | :--- |
| `nv-backend` | Private API, workers, Flower, audit verify and export CronJobs, ingress and HTTPRoute, TUS receiver, finalizer and cleanup, optional job output and log PVCs. API and workers mount the broad CephFS tree and `/dev/fuse`. |
| `nv-backend-init` | Redis broker, Redis store, go-informer, init job, Redis commander, tenant-bootstrapper autoscaler RBAC and network policies. |
| `nv-public` | Public API. |
| `nv-apps` | Workload namespace: restricted-profile and job-profile service accounts and VAPs, baseline and restricted NetworkPolicies, priority classes and image-pull secrets. |
| `nv-backend-test-job` | Test-only workload. |

The shipped namespace split is release namespace (typically `nuvolos`) for the backend, `nv-apps` for workloads, `envoy-gateway-system` for the gateway and `nv-logging` for the session log store (`app/core/session.py:260-275`). These are chart defaults and can be configured; a deployment must record its actual values.

The Helm render is not the deployment. PostgreSQL, the Ceph clusters, object storage, DNS and certificates, Envoy Gateway, OpenSearch and tenant control planes are external prerequisites. A successful `helm install` does not prove that the edge, storage or audit path is healthy.

### 11.2 Tenant clusters

A tenant cluster is a cozystack/Kamaji hosted control plane created from a `kubernetes-switchcloud` CR. Bootstrap is resumable through the stages `talos_image -> cluster -> workload_infra -> restricted_profile -> ingress_prereqs -> storage -> linkerd -> ingress_dns -> gpu -> verification` (`app/core/tenant_cluster.py:40-50`). The backend records `bootstrap_stage`, `restricted_profile`, `admission_mechanism` and `jobs_ready` only after the Job succeeds; a failed Job downgrades the claim (`app/core/tenant_cluster.py:4241-4360`).

The backend reaches a tenant through a stored kubeconfig and Secret (`TenantCluster.kubeconfig_srid`, `kubeconfig_secret_name` and `kubeconfig_secret_namespace`) and requires an explicit `tenant_tcid` for tenant-class jobs (`app/model/tenant_cluster.py:1-220`). A tenant-class run without that binding fails `run_tenant_unresolved` before any Secret or Job. Tenant node pools are resynced from the provider; space placement then resolves the tenant and allowed pools.

### 11.3 Switches that change availability

| Key | Default | Effect |
| :--- | :--- | :--- |
| `COMPUTE_JOBS_ENABLED` | `false` | No job submit or mint; a submit is refused with `job_submit_disabled`. Reads, cancel, receipts, logs and pool inventory remain live, and the job UI routes remain available and show refusals. Enabling requires job output and log PVCs and tenant readiness. |
| `JOB_POOL_QUEUE_ENABLED` | `true` | An over-cap submit becomes a queue hold; otherwise it returns 429. |
| `JOB_POOL_QUEUE_MODE` | `{}` | Per-pool `cap`, `kueue` or `fallback`; default `cap`; no Kueue deployment. |
| `AIRLOCK_DOOR_BASE_URL` | `null` | If null and the Host is not allow-listed, release raises `RuntimeError` rather than building a link from an unapproved Host. |
| `AIRLOCK_RUN_OUTPUTS_ROOT`, `JOB_LOG_ROOT`, `JOB_LOG_STAGING_ROOT`, `JOB_OUTPUT_STAGING_ROOT` | `null` | These four roots are boot-checked when jobs are enabled: a missing or unusable directory aborts process start. |
| `JOB_SELECTION_STAGING_ROOT` | `null` | Not boot-checked. Without it, the submit/copy fallback for a selected input is unavailable; resolution fails at submit rather than at boot. |
| `SESSION_CHANNEL_CONTROLS_VERIFIED` | `""` | Comma list of `channel:control`; empty or an unknown token denies Controlled starts. |
| `KASMVNC_POLICY_VERIFIED_SPIKES` | `""` | Must contain `mount_precedence`, `cut_text_size` and `dlp_schema`; empty or partial refuses Controlled KasmVNC starts. |
| `KASMVNC_UNCOVERED_CHANNELS` | `""` | A deployment may declare Guacamole and web-IDE clipboard gaps; otherwise those starts refuse. |
| `TRE_CLOSEOUT_LEGAL_REVIEW_REQUIRED` | `false` | Enables the optional close-out legal decision. |
| `AUDIT_CHAIN_MODE` | `enforce` | `off` is accepted only in local and test environments. |
| `AUDIT_EXPORT_ENABLED` / chart `auditExport.suspend` | suspended | Export does nothing until destination, GPG key and enablement are set. |

### 11.4 Operational cadence

- Audit verification at 02:17 UTC.
- Audit export at 02:30 UTC when enabled.
- TUS cleanup every five minutes when the receiver is enabled.
- The airlock reaper, stuck-run sweep, job reconcile and other sweeps run on the deployment's external scheduler.
- Restic prune is a separate maintenance action, not part of snapshot deletion.

Replication and backup of PostgreSQL, the Redis instances and the Ceph clusters are deployment concerns. The charts do not make the Redis deployments highly available: both use a single replica and `Recreate`, so a restart is a broker or cache outage.

## 12. End-to-end flows

**Gate coverage.** `assert_protected_work_allowed` is called by application start, file write, TUS upload, instance creation, import submit, export submit/promote, run submit, copy and clone. It is not called by job submit (`app/core/runs/job_service.py:85,828-926`) or by release (`app/core/airlock/decide.py:516-635`). Those two paths therefore do not inherit the project-state refusal; a suspended or closed project can still reach them when their other gates pass.

The flow below shows the governed output path across the planes described above. It is the path the platform can gate and record; the surrounding network and session paths are not equivalent.

```mermaid
flowchart LR
  S["Requester stages exact files"] --> SUB["Submit<br/>frozen selected manifest<br/>coverage_basis=owner_approved_subset"]
  SUB --> CH["Assigned checker claim<br/>read-only inline view"]
  SUB --> OA["Data owner source approval<br/>bound to request fingerprint<br/>gates release, not review"]
  CH --> DEC{"Checker decision"}
  DEC -- "return or reject" --> NO["No release"]
  DEC -- "approve" --> REL{"Separate release act<br/>data owner or data-owner-backed<br/>RELEASE_AUTHORITY"}
  OA --> REL
  REL -- "refused: bytes changed,<br/>blocking checks, missing basis" --> NO
  REL -- "link minted" --> DOOR["Single-use door link<br/>TTL 3600 s, 30-day long-stop"]
  DOOR --> DEL["Recipient redeems once<br/>GET streams, HEAD does not"]
  DEL --> EVD["Delivery evidence written<br/>after the stream"]
```

### 12.1 Create a project and start a Controlled session

1. A browser reaches Envoy Gateway, then the private API. An Auth0 JWT or a personal API key resolves the connection.
2. Route authorisation checks instance editor and space access. Controlled work also passes `assert_protected_work_allowed` for project state and tier.
3. Controlled start gates are not in the order they are often listed. The traced `start_app` order is project state, admission preflight for storage, network policies, VAP/profile and class, then the image allow-list (mode `off`, `shadow` or `enforce`; default `off`, so only `enforce` refuses), then KasmVNC policy spikes, clipboard channel coverage and file-transfer, download and print attestation, then node-pool visibility and pin (`app/core/spawner.py:3937-3951,2121-2151,4163-4190`). Other entry points must be traced separately.
4. The spawner creates the Deployment, Service and NetworkPolicy in `nv-apps` or the tenant cluster, mounts the instance volume and sidecars, and records the `ApplicationSession`.
5. The informer pushes Deployment and Pod status. The browser reaches the application only through the sidecar and proxy; the proxy cookie is minted by the backend.
6. Stop comes from the user, an operator, inactivity, budget or close-out. `stop_app_session` updates the row and stops the workload. A gate refusal is typed and creates no object; a failed pod is reported by the informer failure path and is not silently retried without a new request.

### 12.2 Upload through TUS

1. The client creates or updates an upload. The receiver calls the backend authorisation endpoint with the opaque bearer and upload identity.
2. Bytes land only in the restricted `/tus-staging` volume. The receiver never mounts the broad CephFS tree.
3. On completion the backend queues a finalizer. The finalizer copies into instance or snapshot storage and updates the manifest.
4. Cleanup retires cancelled or expired batches. Completed batches are retained for 24 hours by default.
5. A full staging volume or a failed authorisation returns 503 or 4xx. A stale finalizer is retried from the trusted manifest; isolation mode uses no direct-to-CephFS path (`tus_isolation.py:1-40`; `app/core/tus_finalizer.py:1-60`).

### 12.3 Snapshot and backup

1. A snapshot request checks the project gate and restic migration status.
2. `create_snapshot` creates a CephFS subvolume snapshot; when `has_tables`, it clones the Snowflake schema and tables and rescans metadata.
3. The development snapshot path is recorded. An auto-snapshot policy may also run.
4. A backup resolves the restic target, gets or creates the per-organisation encryption Secret for S3, and runs restic.
5. Snapshot deletion removes the Ceph snapshot and volume. Restic prune is a separate maintenance action.
6. A migration in progress refuses snapshot, delete and start. A restic failure leaves the row and status for retry. A table-clone failure rolls back the Snowflake side.

### 12.4 Submit and observe a job

1. A human uses `/orgs/<oid>/jobs`; an agent uses `/v1/jobs`. The six gates are pause, matrix, tier, pool, placement and cap. There is no project-state gate here: a suspended or closed project can still submit a job (`app/core/runs/job_service.py:85,828-926`).
2. The target is resolved and frozen server-side: the `COMPUTE_JOB` pool, node pool, pricing and placement verdict. A caller cannot name a class.
3. Submit writes the run, spec, attempt and dispatch intent in one transaction. A cap hold keeps `MINTED` with no intent.
4. `K8S_JOB` mint creates a per-run Secret and a `batch/v1` Job on the resolved cluster, with the restricted profile, no service-account token, deadlines and backoff zero.
5. Observation uses informer events, a direct Job read and the reconcile sweep. A cluster outage is not treated as a lost Job. Informer staleness can hold a `LOST` decision for up to two stale windows.
6. At the terminal state, output settlement writes the manifest and opens a `job_output` airlock; log collection writes approved ranges and opens a `job_log` airlock; spend is settled and the finalizer cleans up.
7. Tenant unresolved or not ready refuses before mint. An exceeded mint budget terminalises the attempt. A missing boot-checked root fails the boot; a missing `JOB_SELECTION_STAGING_ROOT` removes the submit/copy fallback and fails resolution. The reconcile sweep repairs a terminal run with a live Job.

### 12.5 Release through the output airlock

The flow diagram above is this sequence. The operational checks are:

- A byte change after approval invalidates the approval; release re-hashes and refuses.
- Missing owner approval, a coverage gap, a manifest and basis mismatch, an unreviewed manifest entry, or a required check that is `fail` or `not_performed` refuses release with `check_not_performed` where applicable. Checks are advisory at submit; they are blocking at release, not advisory.
- A dropped stream does not mark delivery. Re-issue is a new governed action by a release authority, not the requester. A timeout never releases.
- The recipient never sees a link before the separate release act, and the requester cannot release their own request.
- Release is not project-state gated: a suspended or closed project is not denied by `assert_protected_work_allowed` (see §9.1 and §13).

### 12.6 Close out

1. A project writer records a structured disposition row for each of the eight planes.
2. An independent approver approves execution; the executor cannot be the close-out decider.
3. The executor revokes access, stops observed sessions and stops runs where the executor holds the governed operator authority.
4. Each observation is recorded as a check. The project becomes `Closed` only when every check passes.

A non-sysadmin `CLOSEOUT_EXECUTOR` cannot cancel open runs. The workload check fails, and `Closed` is not written; the project stays `closing`. That is the correct fail-closed outcome, not a UI defect. Residual organisation roles and human API keys are reported as residual rather than revoked, and an organisation-derived data-access row blocks `live_grants` (`app/core/closeout.py:341-370,420-480,860-992`).

## 13. Failure modes and residual limits

| Failure or limit | Observed behaviour | Evidence |
| :--- | :--- | :--- |
| PostgreSQL unavailable | API and workers fail. A transactional audit write aborts the caller's mutation rather than committing without evidence. | `app/core/audit.py:1240-1300` |
| Redis broker down | Celery enqueue and publish fail. Rate limits fall back to in-process memory. Already-running work is not stopped. | `app/__init__.py:1487-1520`; `app/core/utils.py:1436-1446` |
| Redis store down | Agent-key cache misses hit the database; a revoked key can remain accepted for up to 60 seconds. Restic migration refuses to claim. Airlock re-issue and probe guards fail open. | `app/core/agent_credentials.py:1-35`; `app/core/airlock/door.py:883-900` |
| Informer down | Sessions keep running. Run and Job observation is pull-based; a live Job is not declared lost on informer silence. Loss can be delayed by up to two stale windows. | `app/core/runs/job_health.py:1-54`; `app/core/runs/executors.py:495-520` |
| Tenant API unreachable | Mint and observation fail closed or skip. A cluster outage is not "Job gone". A tenant-class run without `tenant_tcid` refuses `run_tenant_unresolved`. | `app/core/runs/dispatch.py:163-175`; `app/core/runs/job_reconcile.py:1-30` |
| `AIRLOCK_DOOR_BASE_URL` unset | Release can raise `RuntimeError`. No link is silently built from an unapproved Host. | `app/core/airlock/door.py:114-130` |
| Output or log root unset | The four boot-checked roots abort a jobs-enabled boot if missing. A missing `JOB_SELECTION_STAGING_ROOT` is not boot-checked; it removes the submit/copy fallback and fails resolution. | `app/core/runs/contract.py:294-298`; `app/core/runs/service.py:990-1002`; `app/core/runs/job_outputs.py:1-70` |
| Session attestation missing | A Controlled start is refused with `kasmvnc_policy_unverified`; no session starts without the attestation. | `app/core/spawners/kasmvnc_policy.py:502-530` |
| Egress evidence `OPEN` | Agent placement refuses `profile_not_available`, so batch remains unavailable. Human Controlled sessions depend on the admission profile, not egress proof. | `app/core/tre/egress.py:252-260,640-665`; `app/core/runs/placement.py:1-120` |
| Placement record undecided | Even a `PROVEN` class refuses agent placement while the pilot is `blocked`/`undecided` or the placement record is absent; the gate returns `placement_undecided`. | `app/core/runs/placement.py:288-308,510-565`; `app/core/tre/readiness/pilot.json` |
| Job submit project-state bypass | A suspended or closed project can still submit a job while jobs are enabled. `submit_job` enforces the six gates but does not call `assert_protected_work_allowed`. | `app/core/runs/job_service.py:85,828-926`; `app/core/runs/service.py:1386,1422` |
| Release project-state bypass | Release re-reads tier and request state but not the project-state gate. Close-out blocks `submitted`, `in_review` and `approved` requests, not a `decided` one. | `app/core/airlock/decide.py:516-635`; `app/core/closeout.py:46-49` |
| Close-out executor without sysadmin | Sessions and applications stop; open runs cannot be cancelled, so the workload check fails and `Closed` is not written. | `app/core/closeout.py:341-370,420-480,860-992` |
| Close-out residual grants | Organisation roles and human API keys are organisation- or connection-scoped and are reported as residual, not revoked. An organisation-derived data-access row blocks `live_grants`. | `app/core/closeout.py:390-480` |
| No purge | Airlock and import rows, audit rows and other evidence are not pruned by a job. Tenant `data_retention_period` is unused. | `app/core/tre/retention.py:1-140`; `app/model/tenant.py:43-50` |
| Delivered copies | A recipient can copy or download. There is no revocation or deletion evidence after delivery. External model providers are outside platform control. | `04_for_compliance_and_legal.md:612-619` |
| Internet egress | Controlled sessions are not blocked by default. Screenshots, retyping and browser-owned channels remain. | `01_start_here.md:189-198`; `charts/nv-apps/templates/network_policy.yaml:1-40` |
| Single Redis | Both Redis deployments are single-replica `Recreate`; a restart is a broker or cache outage. | `charts/nv-backend-init/templates/redis-deployment.yaml`; `redis-store-deployment.yaml` |
| No Kueue | The per-pool cap has no preemption or borrowing. Kueue mode is a bypass seam with no controller installed. | `app/core/runs/job_queue.py:1-120` |
| TUS staging full | The receiver returns admission or freeze errors. A finalizer backlog delays visibility. There is no unbounded staging write. | `tus_isolation.py:1-40`; `app/core/tus_finalizer.py:1-60` |
| Audit export not activated | The export CronJob is suspended by default. The tenant has no off-platform copy until configured. | `charts/nv-backend/values.yaml:247-264` |
| Audit unsigned | Receipts and rows are unsigned. A database-level rewriter can recompute the unkeyed chain. | `04_for_compliance_and_legal.md:207-220` |
| Operator access | Break-glass is the governed impersonation route, but operators still hold cluster and database access. There is no operator blindness. | `04_for_compliance_and_legal.md:220,448-452` |
| No production tenant class | Only `C4_kamaji_tenant_sim` exists. A dedicated tenant can be provisioned, but production tenant evidence cannot be signed. | `app/core/tre/roster.py:24-45` |

## 14. North-star end state

The end state is a coherent infrastructure where every control claim has an enforcing path, a deployment class and signed evidence. It is not a claim about this release. Each row below is **Target** unless it says otherwise.

| Area | Target end state | What must be true first |
| :--- | :--- | :--- |
| Protection levels | L2 Locked and L3 Enhanced are real tier values with database CHECK constraints, UI, policy and evidence. L2 is batch-only; L3 adds dedicated placement and per-plane custody. | Add tier values and CHECKs, then a batch-only policy, dual control, contained reviewer sessions and dedicated placement. Today the tier CHECK accepts only `open` and `controlled`. |
| Researcher batch | Batch is enabled per tenant after `jobs_ready`, with signed class evidence, a decided fresh placement record, agent eligibility, real output and log roots, and a deliberate choice between the database cap and a deployed Kueue queue. | `COMPUTE_JOBS_ENABLED=true`, all class/control cells `PROVEN`, a decided placement record that covers the run and class, every tenant proof, and an operator schedule and monitoring. |
| Project-state gate at job submit | `submit_job` calls `assert_protected_work_allowed` before any run, spec or Secret exists; a suspended or closed project refuses the submit. | Add the gate to the job submit path and test the refusal envelope; today the six job gates do not include project state. |
| Project-state gate at release | Release is denied for a suspended or closed project, or the wind-down exception is explicit and documented. | Decide whether `Closed` must refuse release, then call the project gate in `release_request` or record the exception; close-out currently blocks open airlock states, not `decided`. |
| Network | Controlled and above have default-deny egress with per-project destination policy and a visible grant ledger. Restricted Jobs get declared destinations only. | Implement an egress policy object and enforcement; today the baseline is default-open and the restricted policy is a separate, partial boundary. |
| Session channels | Every interactive channel has a server-side control or is explicitly declared uncovered; a contained reviewer session exists at L2/L3. | Replace browser-owned clipboard paths or keep them declared; add the contained reviewer session and dual control. |
| Import intake | A per-request quarantine, configured checks, custodian decision, published read-only dataset version and a read-only mount. | Build the quarantine storage path, check engine, publication and mount; today `assert_intake_available` always refuses. |
| Output custody | A staging census or declared coverage report, recipient-side evidence and expiry, and a release that can prove what was reviewed. | Add a census/coverage report and recipient evidence; today the manifest is the requester's selection, not a staging census. |
| Key custody | Per-plane encryption with documented custody, customer-managed keys where the entire in-scope storage set is covered. | Add a per-plane encryption control and full storage coverage; today `master_encryption` is `target_model` and underlying storage encryption is a deployment claim. |
| Retention | Per-class enforced retention and deletion, backup expiry evidence, airlock and import purges, and a wired tenant retention field. | Add prune jobs and enforcement, then evidence the expiry; today there is no purge and the tenant field has no reader. |
| Evidence | Signed class snapshots, a production dedicated-tenant class, signed audit checkpoints and an external anchor. | Add the production `kamaji_tenant` class, sign the snapshots, and sign or anchor the chain; today the snapshot is `pending_signoff` and the chain is unkeyed. |
| Capacity | A real queue with LocalQueue/ClusterQueue objects, borrowing and preemption, chain budgets and RDMA isolation where promised. | Deploy and operate Kueue or an equivalent scheduler; today only the mode strings exist. |
| Close-out | A governed run-stop authority for the executor, residual-grant handling and complete per-plane evidence. | Give the executor a scoped operator authority or require a sysadmin operator; today a non-sysadmin cannot cancel open runs. |
| External copies | Recipient-side evidence and expiry, an external-copy inventory and a model-provider policy. | Add recipient evidence, inventory and policy; today there is no revocation or proof of deletion after delivery. |
| AI mediation | A model endpoint allowlist, prompt and response evidence, and an AI artefact plane if the product promises one. | Add the endpoint policy and evidence store; today an external model call is ordinary egress. |
| Cross-space transfer | A two-decision source-export and destination-import route. | Implement both decisions and a governed transfer; today transfer into Controlled and copy-out of Controlled are refused. |
| Operator access | Time-bound, dual-authorised and scoped operator access, with no operator-blindness claim. | Add scoped, expiring operator grants and evidence; today break-glass is partial and infrastructure access remains. |

The north star does not promise air-gapping, confidential computing, remote attestation, complete erasure while a copy exists, or operator blindness. Those limits apply at every level.

## 15. Source anchors

### Platform and models

- `app/model/tenant.py:15-80,96-180` — tenant and tenant roles.
- `app/model/org.py:7-80` — organisation.
- `app/model/resource_pool.py:20-60,117-274,390-470` — pool types, hierarchy and mappings.
- `app/model/space.py:17-39,120-130,188-260,247-280,350-355` — space types, tier, placement and the CHECK.
- `app/model/instance.py:21-150` — instance.
- `app/model/node_pool.py:39-140` — node pools.
- `app/model/tre_closeout_disposition.py:13-34` — the eight close-out planes.

### Control plane and data

- `app/__init__.py:505-579,820-932,1487-1520,1704-1721` — route and auth split, queues, limiter, private API.
- `app/core/audit.py:1050,1079,1240-1330`; `app/core/audit_chain.py:1-40,219-228` — audit writer, async failure handling and chain.
- `app/core/tre/sweeps.py:62-262` — sweep registry.
- `app/core/tre/roster.py:24-45`; `app/core/tre/deployment_limits.py:52-155` — class roster and limit profile.
- `app/core/tre/egress.py:252-260,640-665`; `app/core/tre/egress_verdicts.json` — egress verdict and placement gate.
- `go-informer/main.go:46-49,684-745`; `go-informer/jobs.go:1-70` — informer watches and job lane.
- `app/controller/job_observe_controller.py:1-80` — job observe route.
- `app/core/runs/executors.py:495-520,757-1035,1011-1020`; `app/core/runs/job_reconcile.py:1-30`; `app/core/runs/job_health.py:1-54` — execution, observation and reconciliation.
- `app/core/runs/job_service.py:1-80,85,828-926`; `app/core/runs/job_queue.py:1-120`; `app/core/runs/job_target.py:1-80` — job gates, submit and target freezing; submit has no project-state gate.
- `app/core/runs/job_outputs.py:1-70`; `app/core/runs/job_logs.py:1-60,876-940` — output and log staging.
- `app/core/runs/placement.py:1-120,288-308,510-565`; `app/core/space_placement.py:1-58`; `app/core/admission.py:357-442` — placement gate (class, eligibility, decided record) and admission.
- `app/core/tenant_cluster.py:40-50,4241-4360` — bootstrap stages and readiness.
- `app/core/session.py:185-280,409-430` — session logs and log-store namespace.
- `app/core/spawners/kasmvnc_policy.py:45-60,78-80,150-187,190-202,400-530` — clipboard policy, per-space ConfigMap, spike and channel attestation.
- `app/core/spawners/restricted_job.py:1518-2472` — restricted Job builder.
- `app/core/closeout.py:25-38,341-370,420-480,520-620,860-992` — close-out checks and the closed gate.
- `app/core/tre/retention.py:1-140`; `app/core/audit_coverage.py:60-230` — retention and coverage.

### Airlocks, identity and audit

- `app/core/airlock/decide.py:1-10,220-320,410-481,520-690` — decision and separate release.
- `app/core/airlock/access.py:150-230`; `app/core/airlock/checkers.py:129-230,380-470`; `app/core/airlock/door.py:1-130,418-508,540-610,883-900` — authority, checkers, reissue window and door.
- `app/core/custody/imports.py:699-1036,1408-1418`; `app/core/custody/owner_approval.py:137-208,186-210,327-397,419-507` — import custody, owner approval and the decider/approver SoD block.
- `app/core/break_glass/service.py:1-30`; `app/core/break_glass/scope.py:70-88`; `app/authentication.py:592-665` — break-glass; the scope check is one `oid`.
- `app/core/agent_credentials.py:1-60`; `app/core/cookie.py:1-95` — agent keys and proxy cookie.
- `app/core/audit_export.py:1-60`; `doc/tre/audit-export.md`; `doc/tre/verdict-page.md:1-60` — export and verdict.
- `doc/tre/readiness/README.md`; `app/core/tre/readiness/pilot.json` — readiness state (`blocked`, placement record `undecided`).
- `app/controller/airlock_controller.py:1828-1836,2820-2880,3671-3735`; `app/controller/custody_controller.py:806-820` — review/release ordering, reissue and the legacy decide-release alias.
- `app/core/closeout.py:46-49` — close-out blocks `submitted`, `in_review` and `approved`, not a `decided` request.
- `app/core/runs/contract.py:294-298`; `app/core/runs/service.py:990-1002` — the four boot-checked roots and the un-boot-checked selection root.

### Charts and deployment

- `charts/nv-backend/values.yaml:26-44,197-264,312-325` — ingress, job storage, audit jobs, replicas.
- `flask_default_variables.yaml:29-37,90-123,691,745` — airlock windows, session attestations, proxy cookie and job switch.
- `charts/nv-backend/charts/nv-backend-workers/values.yaml:95-138` — worker queues and replicas.
- `charts/nv-backend-init/values.yaml:55-62` — informer namespace and secret watch.
- `charts/nv-apps/templates/network_policy.yaml:1-90` — baseline and restricted network policies.
- `charts/nv-apps/templates/restricted_profile.yaml:1-120` — restricted service account and VAP.
- `charts/nv-apps/templates/job_profile.yaml:1-80` — job profile.
- `cluster-component-installer-tre/docs/tenant-cluster-deployment-steps.md` — tenant ingress and deployment steps.

### Documents

- `01_start_here.md:53-71` — hierarchy and data planes; `73-121` — airlocks; `124-180` — sessions, audit and verdict; `184-207` — levels and break-glass; `219-232` — lifecycle.
- `02_for_project_teams.md:180-196` — size enablement; `452-484` — close-out.
- `03_for_researchers.md:36-84` — levels and storage; `115-154` — session controls; `256-309` — batch and output.
- `04_for_compliance_and_legal.md:14-44` — status and limits; `184-220` — audit; `227-269` — lifecycle and close-out; `448-452` — break-glass; `612-619` — honest limits.
- `05_glossary.md` — definitions plus deployment status; the deployment profile remains the status authority.
