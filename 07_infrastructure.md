# Infrastructure

This page maps the infrastructure behind a Nuvolos Trusted Research
Environment (TRE): the control plane, the workload and data planes, identity
and ingress, sessions, airlocks, audit, deployment and operations. It is
written for platform operators, hosting operators, security architects, auditors and
technical project owners, and it is the reference that acceptance tests and
implementation work are measured against.

## 1. About this page

### Scope

In scope: the shared parent cluster, tenant clusters, the control plane,
storage and data planes, compute placement, edge and network, session
delivery, airlocks, audit and evidence, the operations plane (monitoring,
alerting, CI/CD and privileged access), and the configuration that shapes a
deployment.

Out of scope: commercial terms, legal sufficiency, organisation policy and
individual project configuration. Those are covered in
[02_for_project_teams.md](02_for_project_teams.md) and
[04_for_compliance_and_legal.md](04_for_compliance_and_legal.md). Roles, grants, the action catalogue and the level
matrices are in
[06_role_system.md](06_role_system.md). Vocabulary is defined in
[05_glossary.md](05_glossary.md).

### Evidence is per deployment

A control is a property of code, configuration and infrastructure together.
Nuvolos therefore states its controls per **cluster class**: each class has a signed-off evidence record, and the verdict page shows the state of every
control on every class. A deployment offers a protection level only on
classes whose evidence covers that level's controls. §10.3 describes the
verdict page.

### Protection levels in one paragraph

Four levels exist. **Open (L0)** is ordinary Nuvolos. **Controlled (L1)** is
governed interactive research: sidecar-delivered sessions, default-deny
egress with approved destinations, import and output airlocks, agents with
sponsors, and batch jobs. **Locked (L2)** is batch-only: no researcher
sessions, no internet, approved pinned software, whole job-input approval,
two independent checkers and a contained reviewer session. **Enhanced (L3)**
is Locked on a dedicated deployment — a complete, separate Nuvolos
installation — with per-plane documented custody and tighter platform operator access (§7.4).
Enhanced is the only level that requires its own deployment.

## 2. Topology and plane vocabulary

A deployment has two kinds of Kubernetes control plane. The **parent**
cluster is the TRE control plane: it runs the APIs, workers, informer, audit
jobs and, unless a space resolves to a tenant, the session and Job workloads.
A **tenant** cluster is a separate control plane with its own API server,
go-informer, `nv-apps` namespace and storage classes, reached by the parent
through a stored kubeconfig. Parent and tenant are separate clusters, not
namespaces of one cluster.

The job-to-model-gateway route applies at Controlled only. At Locked and Enhanced the model gateway route is refused (§7.1, §7.3).

```mermaid
flowchart TB
  subgraph U["Users and automation"]
    B["Browser or desktop"]
    C["CLI or API client"]
    A["Agent principal<br/>agt- key"]
  end

  subgraph E["Edge — parent deployment"]
    GW["Envoy Gateway HTTPRoute<br/>Coraza WAF, fail closed<br/>rate limits"]
    TRT["TUS HTTPRoute"]
  end

  subgraph P["Parent cluster — TRE control plane"]
    API["nv-backend-api<br/>private /v1"]
    PUB["nv-public-api"]
    WK["Celery workers<br/>critical · normal · low<br/>docker_export · tus_finalizer"]
    RB[("Redis broker, HA")]
    RS[("Redis store, HA")]
    PG[("PostgreSQL<br/>app schema + audit.audit_event")]
    INF["go-informer<br/>Deployments · Pods · Nodes<br/>Jobs · Services"]
    SCH["Sweep scheduler"]
    CR["Audit verify<br/>Audit export"]
    TUS["TUS receiver and finalizer"]
    MG["Model gateway"]
  end

  subgraph D["Data planes"]
    FS["CephFS instance subvolumes"]
        TBL["Tables<br/>Snowflake (Nuvolos-hosted default)"]
    SNP["Ceph + Snowflake snapshots (Nuvolos-hosted default)"]
    BKP["Restic backups<br/>Azure Blob or S3"]
    BLK["Bulk storage<br/>Azure Files · Ceph RGW S3 · CephFS-EC"]
    STG["Staging and quarantine<br/>TUS · import · job output/log · airlock"]
    LOG["Session logs<br/>Fluent Bit / OpenSearch"]
    EXT["External store<br/>tenant S3 · Snowflake external (Nuvolos-hosted default) · recipient"]
  end

  subgraph WL["Workloads"]
    SES["Session Deployment + Service + NetworkPolicy<br/>application + x-sidecar"]
    JOB["batch/v1 Job<br/>restricted job profile"]
  end

  subgraph T["Tenant cluster — separate control plane"]
    TAPI["Tenant API + go-informer"]
    TWL["Tenant nv-apps<br/>sessions and jobs"]
    TST["CephFS / S3 CSI"]
  end

  subgraph AIR["Airlock boundary"]
    DOOR["Public door<br/>single-use capability URL"]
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
  SCH --> API
  API --> SES
  API --> JOB
  API --> TAPI
  TAPI --> TWL
  TST --> TWL
    WK --> FS
  WK --> TBL
  SES --> TBL
  JOB --> MG

  WK --> SNP
  WK --> BKP
  WK --> BLK
  API --> STG
  WK --> STG
  TUS --> STG
  SES --> FS
  SES --> BLK
  SES --> LOG
  SES --> MG
  JOB --> STG
  API --> EXT
  API --> DOOR
  STG --> DOOR
  DOOR --> RCP
  CR --> PG
```

The gateway lives in `envoy-gateway-system`; workloads live in `nv-apps` on
the parent or a tenant; the session log store is `nv-logging`; the backend
release namespace is typically `nuvolos`. PostgreSQL, Ceph, object storage,
DNS, certificates, Envoy Gateway, OpenSearch and tenant control planes are
external prerequisites that each deployment provisions alongside the Helm
charts.

The **workload boundary** is the line around a session or Job pod. Bytes
cross it only through governed surfaces: the session application, reached
through its sidecar and the platform proxy; the approved egress destinations
and the model gateway; the import quarantine; and the airlock door. Each of
these surfaces is gated and recorded.

### Plane vocabulary

| Term | Meaning on this page |
| :--- | :--- |
| **Control plane** | The layer that configures and enforces access, protection levels, requests and records: the parent API, workers, database, informer, scheduler and audit jobs. It is separate from the workloads it governs. |
| **Data plane** | A distinct place where data can sit. Eight planes carry close-out disposition rows: `instance_files`, `tables`, `bulk_storage`, `snapshots`, `backups`, `external_store`, `logs`, `staging`. Close-out also records a key disposition. |
| **Workload plane** | The pods, Deployments, Services and Jobs that run application or analysis code, in `nv-apps` on the parent or a tenant. |
| **Edge** | Envoy Gateway, its HTTPRoutes, the Coraza WAF, rate limits and TLS termination. |
| **Operations plane** | The tools and identities that run the platform: monitoring and alerting, the central log store, CI/CD, platform service accounts and every privileged access path (§7.4, §11.5). |
| **Cluster class** | An infrastructure enforcement and evidence scope, such as `serverscom_parent`, `azure_vmss_burst`, `kamaji_tenant` or `azure_aks`. |
| **Deployment** | A specific combination of infrastructure, configuration and operating entity. Evidence claims are per deployment and per class. |
| **Dedicated deployment** | A complete, separate Nuvolos installation — its own cluster, API, database and audit store — serving one tenant. Required for Enhanced. A dedicated deployment is an installation whose clusters each have a cluster class. |
| **Tenant** | The customer under contract, represented by its account resource pool and the pools beneath it. Pool mappings decide which organisations and spaces belong to a tenant; audit views and notices follow them. A tenant may run on shared clusters, on a tenant cluster or on a dedicated deployment. |
| **Egress** | Data leaving a project. Every egress path is either an airlock, an approved destination, the model gateway, the name resolver (§7.1), or refused. The governed routes are listed in the channel register (§7.5). |
| **Staging** | A restricted intermediate area: TUS upload staging, import quarantine, job output and log staging, and airlock content and manifests. It is never the instance filesystem. |

## 3. Tenant, organisation, space and instance

The platform hierarchy and the infrastructure hierarchy meet through the
resource pool. The database records organisations, resource pools, spaces and
instances; the infrastructure records tenants, clusters, node pools and
namespaces.

| Level | What it is | Infrastructure consequence |
| :--- | :--- | :--- |
| **Tenant** | The customer under contract, with a data retention period. | A tenant is represented by its account resource pool. Organisations and spaces belong to a tenant through pool mappings. The tenant retention period drives retention across its data planes (§5.3). |
| **Organisation** | Customer and administration container: organisation roles, billing, space and resource-pool mapping. | Organisation roles are administrative, never TRE data grants. Audit reads follow resource-pool mappings and never cross tenants. |
| **Resource pool** | The contract object: account and wallet tree, with organisation, space and dataset mappings; owns node pools and budgets. | The nearest account pool in a space's chain supplies the tenant cluster and the allowed node pools. A `COMPUTE_JOB` pool mapping enables batch jobs for a project. Budgets are hard caps: work stops when a budget is reached. Audit and evidence scope follows pool mappings. |
| **Space** | One TRE project or one dataset space. Carries the protection level: `open`, `controlled`, `locked` or `sealed`. | The level applies to every instance, workload and data path in the space. |
| **Instance** | A work area inside a space: files and applications. | An instance is not a security boundary. Instance roles narrow what a person can do; they never widen the space's level gate. |

**Dataset spaces** are curated data assets, not working environments. A TRE
project is one space.

A dataset space has its own record and gate, owned by its custodian. Its
states are `active`, `suspended` and `closed`. While `active` it allows import,
version approval, publication, conditions changes, and close-out of the dataset space. While `suspended` nothing new is imported or published, but conditions can still be changed or revoked. The
information asset owner and controller representative duties attach to it.

A project's mounts, data-use grants, sessions, runs, jobs and imports wait for
`active`. Pre-activation acts are listed in 06 §7.2.

**Placement facts live on the space**: its cluster class, the last passing
preflight report, its pinned node pool and its approved GPU pools. A start
resolves the class from the node pool and tenant record, probes storage,
network and admission, and records the passing report. A request for a node
pool the space is not pinned to, or a GPU pool it is not approved for, is
refused.

**Resources stop.** A project loses its resource-pool mapping, and
the project suspends. A budget stop never suspends a project: it refuses all writes, stops application runs, job runs and anything that reads or writes data, and never deletes. The suspension
sequence is in 06 §7.3, and the freeze is in §5.5 of this page.

### Emergency level raise

A platform operator creates an emergency level raise, and a distinct, named
second approver confirms it on the same guarded route. The tenant is notified.
It goes from Open to Controlled, or from Controlled to Locked, on the same
cluster class, and only for spaces that have a project record. It never applies to Enhanced, which needs a
migration. It is refused for a project in `draft`. When it is confirmed, existing content in the project is frozen as unattested until a custodian attests it (in-place import) or it is deleted; an ordinary level raise names that existing content in its re-attestation. It lasts 72 hours (§11.6). If no ordinary level decision confirms it
by then, the level holds and the project suspends. The confirming ordinary
level decision can be taken while the project is `suspended`.

## 4. Control plane

The parent control plane is a Flask application behind Envoy Gateway, a
Celery worker fleet, highly available Redis for brokering and state, an
external PostgreSQL database, a Go informer, the TUS components, a sweep
scheduler, the model gateway and the audit jobs. User code never runs in
control-plane pods; workloads run in `nv-apps` on the parent or a tenant.

| Component | Runtime and placement | Responsibility |
| :--- | :--- | :--- |
| Private API | `nv-backend-api`, gunicorn | Every authenticated application and TRE route, including `/v1/*`. |
| Public API | `nv-public-api`, same image | Public and bearer surfaces; no private `/v1` routes. |
| Celery workers | Queues `critical`, `normal`, `low`, `docker_export`, `tus_finalizer` | Asynchronous deletes, snapshots and restic, TUS finalisation, notifications and sweep work. |
| Redis broker | Replicated with automatic failover | Celery broker and result backend; rate-limit storage. |
| Redis store | Replicated with automatic failover, append-only persistence | Caches, leases, dedupe and idempotency keys, rate counters, informer event versions. |
| PostgreSQL | External, highly available, with point-in-time recovery | Single source of truth for application state, projects, runs, airlock records and the audit trail. |
| go-informer | Deployment in `nv-apps`, one per cluster | Watches Deployments, Pods, Nodes, Jobs and Services; pushes deployment, pod and node metadata to `/internal/informer/*`. Tenant copies identify themselves with `X-Tenant-Cluster`. |
| Job observe lane | `/internal/informer/jobs/observe` | The single ingestion route for run Jobs and their pods. Binds each event to run attempt, Job UID and tenant, then hands it to the run state machine. |
| TUS receiver | Dedicated pods with a restricted RWX staging volume | Resumable uploads into staging. The backend authorises every request. |
| TUS finalizer | `tus_finalizer` queue or a dedicated Deployment | Moves authorised staging bytes into instance storage (Open, and Controlled once the working-file checks pass) or into import quarantine, with a bounded drain and a lease. |
| Sweep scheduler | CronJobs shipped with the charts | Calls each sweep on its schedule and alerts on staleness (§4.5). |
| Model gateway | Deployment on the parent | The single route for model calls from Controlled workloads to approved providers (§7.3). |
| Audit verifier | Daily CronJob | Recomputes every chain and records the verdict. |
| Audit export | Runs daily; continues when verification fails, with the failed range flagged | Encrypted JSONL to the tenant's destination: a platform bucket, customer S3 or a customer-pull export. |

### 4.1 API split

The private API carries the authenticated product and every TRE route. The
public API is built from the same image and serves surfaces that do not need
a private session. Each route is registered with an authentication category —
public, JWT, JWT with an existing user, personal API key, agent API key, or
the private API-key-or-JWT union. The category is the first gate; the route's
own authorisation is the second. At Controlled and above, a personal API key
is refused on TRE routes unless it was minted from an MFA sign-in (§7).

### 4.2 Workers and queues

Celery uses five queues, each suffixed with the release id so that releases
sharing a broker never consume each other's work. API, public API and worker
replicas are sized per deployment from measured load.

### 4.3 Redis behaviour

Redis holds caches and coordination state. The database stays authoritative
for every decision, and each Redis-dependent behaviour has a defined outcome
when Redis is briefly unavailable:

- **Rate limits** fall back to per-process memory, so requests continue with
  local, approximate limits.
- **Agent-key cache** entries live at most 60 seconds. Every miss reads the
  database, so a revoked key stops working within that bound.
- **Door code attempts** are counted in the database. If the count cannot be
  read, the door refuses the attempt.
- **The link re-issue rate limit** allows the request, so a cache outage never
  blocks a valid re-issue. The door re-checks every release invariant from
  the database at redemption.
- **Restic-migration claims** refuse: without a claim, no migration runs.

### 4.4 Informer contract and observation

The informer watches Deployments, Pods, Nodes, Jobs and Services. Deployment,
pod and node changes are pushed to `/internal/informer/deployments|pods|nodes`.
Services are cached for query endpoints. Tenant job informers do not watch
Secrets. The job lane observes only Jobs and pods labelled with `nv-run-id`,
and posts sanitised Job views and pod events to the job observe route.

Run and Job observation combines three sources: informer pushes, a direct
read of the Job by the executor, and a reconcile sweep. Informer pushes make
observation fast; the direct read and the sweep make it complete. An informer
outage therefore never turns a live Job into a lost one, and a cluster outage
is never read as "Job gone". The informer also meters credit burn for running
jobs, which drives the budget wall (§6.3).

### 4.5 Scheduler and sweeps

The charts ship the scheduler for the sweep registry. Each sweep runs on its
own schedule through `POST /internal/sweeps/<key>`, and the scheduler raises
an alert when a sweep is late or failing. The registry covers the airlock
reaper, import reaper, retention purges, queue metrics, clipboard audit
ingestion, stuck runs, job reconciliation, level drift, run release drain,
admission-bypass expiry and secret deletion. A control bypass ends when its
time box runs out (§10.3), and only controls the evidence record marks as bypassable can be bypassed. Sweeps skip records under a preservation hold, and
the output long-stop, release window, re-issue window and import expiry pause while a project is frozen (§5.5).

## 5. Data planes

Eight data planes carry a close-out disposition row, and close-out also
records a key disposition for each key that protected project data. Backups use per-project keys at Enhanced; elsewhere the per-organisation key stays, and the key disposition states that backups expire on schedule. The
custodian and the platform operator sign each row before the close-out is
approved. A project becomes `closed` only when every check passes (§12.6).
Every other place data can sit maps onto one of the eight, is ephemeral by
design (§5.1), or is a control-plane record (§5.4).

| Plane | Implementation | Controls and lifecycle |
| :--- | :--- | :--- |
| **Instance files** | A CephFS subvolume per instance, mounted as the instance volume. Areas include FILES, home, lib, Application and job output areas. Off-filesystem snapshot files are addressed as `rsf://`; instance files as `nvf://`. | The level and the project state gate every write and start. Direct export surfaces are refused above Open. Personal areas (home folders) are not captured in snapshots. Working-file uploads land here as project files; at Controlled, reading them needs an instance role and a data-use grant. |
| **Tables** | A Snowflake database and schema per space (Snowflake is the Nuvolos-hosted default table store), cloned zero-copy per snapshot, with table and column metadata mirrored in the platform. | Snapshots clone the tables and rescan metadata. Query execution passes the project-state gate and needs an instance role or `BATCH_RESEARCHER`, and, at Controlled and above, the person's data-use grant for the dataset. Provider-side encryption, custody and retention are recorded in the key-custody map. External tables are listed in the `external_store` disposition. |
| **Bulk storage** | Azure Files, Ceph RGW S3 through FUSE, or CephFS-EC, mounted by the platform's storage drivers in a system namespace; workload containers are never privileged. Tenant clusters use a per-credential S3 StorageClass with `Retain`. | Mounts are space- and application-scoped and can be read-only. At Controlled and above, a mount that exposes project data opens only for a workload whose user holds an instance role or `BATCH_RESEARCHER`, and a data-use grant. Tenant S3 credentials are per cluster, scoped to their use and validated. Close-out records the bulk-storage disposition separately from snapshots. |
| **Snapshots** | A snapshot record with a Ceph subvolume snapshot and, when the space has tables, a Snowflake clone. Snapshots come in several types for different uses. | Snapshots are internal copies inside the project. Snapshot download and distribution surfaces are refused above Open; a snapshot leaves only through an airlock. |
| **Backups** | Restic repositories per instance on Azure Blob or S3, each encrypted with a key held in the deployment's key service: a per-organisation key, or a per-project key at Enhanced (Azure Key Vault on Nuvolos-hosted deployments). | Restic migration status blocks delete, snapshot and start while a migration runs. Backups expire on the tenant's retention schedule, and expiry is recorded. |
| **Staging** | TUS upload staging; per-request import quarantine; output staged for airlock requests; approved job-log ranges; airlock content and manifests. | Every staging write is authorised by the backend. Output reaches staging only when a person or agent stages it for a request. A coverage report lists everything staged for a request, so review always shows what was and was not selected. Per-request import quarantine is purged when its import request reaches a terminal state (§11.6); other staging rows and bytes are purged on retention. |
| **Logs** | Session stdout and stderr in the cluster log pipeline (Fluent Bit and OpenSearch), one index per tenant. Job logs in segments on a dedicated volume. | Session log content is visible only inside the running session, with a data-use grant; outside it, people see platform status lines only (start, stop, exit state, size). Platform operators reach log content only through break-glass or the privileged-access register (§7.4), and at Enhanced the `BREAK_GLASS_REVIEWER` approves that access before it starts, except under the emergency exception (§7.4). At Controlled and above, job process output leaves only through the `job_log` airlock; platform status lines are always visible to job members, meaning project members who hold the instance role for the job and, at Locked and above, the space's `BATCH_RESEARCHER` holders. Log retention follows the tenant schedule in both stores. |
| **External store** | Tenant S3 credentials and volumes; Snowflake external tables and stages; the tenant audit-export destination; airlock deliveries to named recipients. | The disposition names every external copy unless the row is `not_present`. A space-to-space transfer goes through the output airlock of the source space, and its recipient is the destination's import quarantine (§7.5). Every egress-ledger entry takes the same approvals (§7.1). |

### 5.1 Mapping the wider data-plane vocabulary

[01_start_here.md](01_start_here.md) names instance files, tables, bulk
storage, customer-owned storage, snapshots, backups, compute-side scratch,
logs, staging and AI artefacts. These are places data can sit; the eight
planes are how close-out accounts for them.

| Named surface | Close-out row | Why |
| :--- | :--- | :--- |
| Customer-owned storage | `external_store` | The external copy is named in the row. |
| Compute-side scratch | None | Scratch is an `emptyDir` inside a session or Job pod. Scratch is node-local and is removed with the pod, so there is nothing to dispose of. |
| AI artefacts | `instance_files`, `logs`, `staging`, `external_store` | Models, weights, notebook output, prompts and responses live as files, Job outputs or logs. Model-gateway prompt and response records live in `logs`. Their content needs a data-use grant (§5.4). Calls to an outside provider are listed in `external_store`. |

### 5.2 Key custody

Each deployment publishes an in-product key-custody map that names, for every
data plane and storage type, the key holder, who can read the key, the subprocessor, the
region, the rotation and the date custody was last verified. A subprocessor register lists
every third party that stores or processes tenant data. Key, identity and
table-store custody are set per deployment by the deployment agreement. Azure
Key Vault, Auth0 and Snowflake are the defaults for Nuvolos-hosted deployments.
Custody works as follows:

- Keys and platform credentials live in the deployment's key service (Azure
  Key Vault on Nuvolos-hosted deployments) and are reached by workload
  identity. No long-lived platform key is stored in a cluster. Per-run Secrets,
  image-pull secrets and tenant storage credentials are scoped to their use.
  A compromised cluster can use workload identity until it is revoked.
- Secret and token columns are encrypted in the application with AES-GCM,
  under a key held in the deployment's key service.
- Restic repositories use a per-organisation key on every backup target, except at Enhanced, where each project's backup repositories use a per-project key. Both are held in the deployment's key service.
- Audit exports are GPG-encrypted to the tenant's recipients.
- Storage-level encryption for Ceph, S3, Azure and Snowflake is recorded per
  class in the evidence record.
- At Enhanced, per-plane documented custody. Keys are separate where the class
  evidence shows it. The tenant may supply customer-managed keys where they
  cover the whole in-scope storage set.

### 5.3 Retention

Retention is set per class of record and enforced by scheduled purges. Other
retention is set per deployment.

- The tenant's data retention period drives the default for data planes, logs
  and backups. Backup expiry is recorded as evidence.
- Audit rows stay hot in PostgreSQL for 90 days. They then move to a
  write-once, encrypted archive. The monthly partition is dropped only after
  the archived copy is verified against the recorded chain head, and each drop
  is recorded with that head. Audit retention is 1, 3 or 7 years by class, with
  a 1-year minimum. The periods by class, counted from the event date, are: 1 year for
  authentication, clipboard and transfer attempts, and pauses; 3 years for
  access-control changes, data access and egress, invitations and requests,
  refusals and failures, and agent and machine actions; 7 years for decisions,
  governance assignments, agreement changes, level and enforcement changes,
  break-glass and privileged access, and deletion and close-out. A tenant may
  extend any period. Audit records cannot be edited or deleted through the
  product; the only deletion is the verified partition drop.
- Airlock requests, decision events, reports, delivery links and import records
  are kept at least as long as their audit rows, so every receipt stays
  reproducible, then purged by the reaper. An undecided output request reaches
  `expired` at its 30-day long-stop (§11.6).
- Job-log segments default to 30 days. Completed TUS staging batches default
  to 24 hours.
- Session logs are kept for 14 days by default; the tenant can change this. A
  preservation hold keeps them while it lasts (§5.5).

### 5.4 Control-plane records

Some records about data live in the control plane rather than in a project's
planes. Each has a stated home, readers and retention:

| Record | Where it lives | Who reads it | Retention |
| :--- | :--- | :--- | :--- |
| Platform database and its backups: manifests with file names, airlock and import records, audit rows | PostgreSQL in the parent deployment (or the dedicated deployment at Enhanced), with encrypted backups | Through the product's own access rules only | Per record class (§5.3); backups on the platform schedule, recorded in the class evidence |
| Redis persistence | Encrypted volumes in the parent deployment | Platform services only | Caches, leases and counters; no file content; short-lived |
| Central log store | OpenSearch in `nv-logging`, one index per tenant | Log content as in §5, with a data-use grant; platform operators only through the privileged-access register (§7.4) | Session logs 14 days by default, adjustable by the tenant, and held under a preservation hold (§5.5); platform logs on the platform schedule |
| Model-gateway records: call metadata, prompts and responses | The project's `logs` plane | Content: holders of a data-use grant. Auditors and owners without a grant see metadata only | Tenant schedule |
| Audit archive: audit rows after their 90 days in PostgreSQL, with airlock and import records | A write-once, encrypted archive | Through the product's own access rules only; platform operators only through break-glass, for reading and repair | 1, 3 or 7 years by event class, minimum 1 year; a tenant may extend |

### 5.5 Freeze and preservation hold

A suspended project is frozen. No protected action starts. Running sessions,
runs and jobs are stopped. The output long-stop, release window, re-issue window and import expiry pause, the link ceiling stays fixed, and an output whose ceiling passed while the project was suspended needs a new request. The long-stop does not pause for platform faults. A preservation hold keeps
logs, home folders and records. No cleanup or deletion runs while the hold
lasts, including the home-folder cleanup on revocation, which never applies to a shared-mode home folder. Suspension triggers and
the close-out sequence are in 06 §7. A budget stop never suspends a project. A protective freeze is a shorter, platform-applied suspension, set under §7.4: it stops running work, revokes live links and applies the preservation hold, lasts 24 hours unless the tenant declares an incident, and lifts without a resume decision (06 §7.3).

## 6. Compute and placement

A **session** is one running application: a Deployment, a Service and a
NetworkPolicy in `nv-apps` on the parent or a tenant. An application-session
record holds start, stop, node pool, size, worker node and stop reason.

A **run** is the governed record for agent and automation work. `/v1/runs` applies the same submit checks as jobs except the pool check, because
runs do not draw on a `COMPUTE_JOB` pool: pause, matrix, level, project state,
placement and cap. Runs use
a single terminal writer, leases, a stuck-run sweep and a dispatch-intent
fence, so each attempt ends exactly once. Agent runs act under the sponsor's
data-use grants and stop when those lapse.

A **compute job** is a run with a job contract and the `K8S_JOB` executor.
Humans submit at `/orgs/<oid>/jobs`; agents at `/v1/jobs`; pool managers read
inventory at `/resource_pools/<rpid>/jobs`. `/v1/runs` sends job-shaped work
to `/v1/jobs`.

### 6.1 Cluster classes

Cluster classes are the unit of infrastructure evidence. Each class has
production and staging entries with their own evidence.

| Cluster class | Role |
| :--- | :--- |
| `serverscom_parent` | The shared parent cluster: control plane, sessions and jobs at the shared levels. |
| `azure_vmss_burst` | Burst capacity attached to the parent for sessions and jobs. |
| `kamaji_tenant` | Tenant clusters with their own Kubernetes control plane, sharing the parent's Nuvolos API, database and audit store. Gives a tenant separate compute at any level up to Locked. |
| `azure_aks` | Managed Kubernetes for deployments that run in a customer's Azure estate. |

Open, Controlled and Locked run on any class whose evidence covers the
level; Locked adds isolated storage. Enhanced runs only on a **dedicated
deployment**: a complete, separate Nuvolos installation with its own cluster,
API, database and audit store, and its own evidence.

### 6.2 Node pools and placement

A node pool is owned by an account, optionally linked to a tenant cluster,
and has a region, cloud, architecture, limits and a short id. Space placement
resolves the nearest account pool's tenant cluster and allowed node pools.
Visibility, overrides and per-subtree disables apply both at start and in the
size list, so a person never sees a size they cannot start. GPU pools are
approved per space.

For jobs, the caller never names a cluster class. The platform resolves and
freezes the target at submit: the `COMPUTE_JOB` pool, the node pool, the
pricing and the placement verdict. A tenant-class job without a resolved
tenant cluster is refused before any Secret or Job exists.

### 6.3 The job lane

The job lane runs batch work under the same governance as everything else in
the project.

**Submit.** A job passes seven submit checks in order: pause, matrix,
level, project state, pool, placement and cap. The spec names the image, the command, the
mounts, the secrets, the resources (CPU, memory, GPU), the topology
(single node, multinode or array), a wall time and a credit budget. The
platform records the project, the issuing instance, the submitter, the
resource pool and the frozen target. Command runs need a data-use grant.

**Inputs.** At Open and Controlled, the submitter selects inputs from the
current state or from a snapshot, and the platform snapshots the selection so
the job's inputs are always reproducible. At Locked and Enhanced, the job
input is a `job_input` airlock request. Code and inputs travel in that request
through a per-request quarantine and the job-input checks, and the researcher
has no other way to bring code in. One assigned `job_input` checker who is not
the requester, sponsor or runner approves a byte-for-byte copy of the selection
and the image digest, and any change invalidates the approval.

**Secrets.** A job secret needs a live approval bound to the job before
submit, from an assigned `secret` checker who is never the secret's creator, last editor or the job runner. At Open and Controlled the checker approves the secret before submit. At Controlled, the secret's destination must be in the project's egress ledger. At Locked and
above the approval runs through the `secret_request` airlock, and the destination must be an internal platform service.

**Execution.** The `K8S_JOB` executor creates a per-run Secret and a
`batch/v1` Job on the resolved cluster with the job profile: the
`nuvolos-job-runner` service account, non-root, read-only root filesystem, no
service-account token, no host namespaces, the GPU allow-set, deadlines,
zero backoff and the level's NetworkPolicy. At Locked and above, only
approved, pinned images run. One container runs per pod;
multinode jobs are homogeneous. A retry is a new run linked to the first, and
it resumes from checkpoints only under the same approved input and image digest.

**Limits.** The wall time ends a job that runs too long. Budgets are hard
caps: the informer meters credit burn against the job's budget, and a job
that reaches its budget stops. Job chains carry a shared budget.

**Observation.** The run record shows image digest, mounts, tenant, node and
topology, start and stop, and platform status lines (start, stop, exit state and size). Informer events, direct Job reads and the reconcile sweep keep
the record current. The disclosure report (below) is a field of the run record.
At Locked and Enhanced, output files appear under platform-assigned anonymised
names until release when the space's output-name anonymisation flag is on. The data
owner sets the flag per space; it is on by default at Locked and Enhanced.
Sizes, exit state and check outcomes stay visible and are listed as residual
channels (§7.5).

**Checkpoints.** A running job may write checkpoints to its checkpoint area
inside the project. Checkpoints are never published: they are not copied to
the output area, they cannot be staged for release, and they are removed with
the run under the project's retention. A rerun or retry resumes from them only
under the same approved input and image digest.

**Outputs and logs.** At the terminal state, the platform copies the job's
declared outputs into the job's output area: an immutable, hashed copy inside
the project that the job never mounts again. Nothing in the output area
leaves the project or becomes a release candidate on its own. At Controlled, a person can
**promote** selected outputs into the project's files, where they stay inside
the project. At Locked and Enhanced, `BATCH_RESEARCHER` promotes outputs by
name into project files, without reading them. Where the output-name flag is on, the name is the platform-assigned anonymised name. At Controlled and above, sending output out of the project is a
separate step: a person or agent stages a selection and submits a
`job_output` request, which follows the output airlock (§9.1). At Open,
outputs are ordinary project files. Log collection scans process output for
secrets and stores it in segments; at Controlled and above, a person or agent
requests the ranges to export through a `job_log` request. At Locked and above, process output reaches the researcher only through a `job_log` request; dry runs on synthetic data, with full logs, run at Open or Controlled (§8). A job stopped by its
budget or wall time also reaches a terminal state, and the declared outputs it
has written are copied the same way. Spend is settled
and the per-run Secret is removed.

**Disclosure report.** Each job writes a disclosure report, a field of its run record: per output, a pass
or fail for each required check, without content. Outputs are keyed by their platform-assigned names where the output-name flag is on. At Locked and Enhanced, check outcomes reach the researcher before release and are listed as a residual channel (§7.5). The researcher can read it.

### 6.4 Queueing and capacity

Every `COMPUTE_JOB` pool runs in one of two queue modes:

- **Cap mode** admits up to the pool's slot cap. An over-cap submit waits as
  `MINTED` with no dispatch intent, and a bounded drain releases it when a
  slot frees. A single-node job takes one slot, a multinode job one per node,
  and an array one per parallel task.
- **Kueue mode** hands admission to Kueue, with a LocalQueue per pool and
  ClusterQueues per node-pool family, so pools can borrow idle capacity and
  higher-priority work can preempt.

`JOB_POOL_CONCURRENCY_CAP` sets a deployment-wide ceiling in both modes.
`COMPUTE_JOB` pool mapping is a deliberate per-project grant and is never part
of an organisation's default allocation.

## 7. Identity, authentication, ingress and network

| Layer | Mechanism | Property |
| :--- | :--- | :--- |
| Human identity | OIDC JWT from the deployment's identity provider (Auth0 on Nuvolos-hosted deployments), RS256, cached JWKS | Sign-in events are ingested from the identity provider into the audit trail. At Controlled and above, multi-factor authentication is required: the identity provider enforces it and the platform checks it on every sign-in. A federated sign-in that carries no MFA assertion is stepped up to platform MFA or refused. A platform operator can act as a person only through break-glass, which is read and repair only. The kernel refuses every decide, approve, release, grant, checker-assignment and receipt-read action from a platform operator, including while impersonating. Guests outside the tenant sign in through federation with their own organisation's identity provider, or through an invited account with MFA, and are marked as guests wherever they appear (06 §3). System flows that act for a person, such as scheduled jobs, run as recorded system principals. |
| Human API keys | Hashed at rest, 60-second read-through cache; at Controlled and above, refused unless minted from an MFA sign-in, with a 12-hour maximum (§11.6) | Revocation takes effect within the cache bound. |
| Agent keys | Principal-bound, `agt-` prefix, SHA-256 at rest, 30-day maximum lifetime at Open and 12 hours at Controlled (minted from the sponsor's MFA sign-in and renewed through workload identity), sponsor and scope validated, database authoritative | Revocation takes effect within 60 seconds. |
| Break-glass | A platform operator requests; a different person approves; one target connection, one tenant; ticket, expiry, notice to the tenant's `BREAK_GLASS_REVIEWER` (or its organisation managers when none is nominated) and audit. At Enhanced the `BREAK_GLASS_REVIEWER`'s approval comes before access, except under the emergency exception (§7.4); at Locked the tenant may opt in to the same approval | Read and repair only; no decision power. The platform operator acts as the target for the ticket's duration, for the window in §11.6. At every level the `BREAK_GLASS_REVIEWER` can end a live grant. Every action is recorded; a tenant contest opens an incident review. |
| Proxy session | Versioned AES-256-GCM `nv_proxy` cookie, HKDF-derived key, 12-hour default lifetime | The cookie delivers a session; it never grants access. No session or access token appears in a URL. A delivery link is a single-use capability URL, hashed at rest and redacted from logs. |
| Ingress | Envoy Gateway HTTPRoute, Coraza WAF that fails closed, rate limits, a separate TUS route | Edge controls sit in front of route authorisation, never instead of it. Every log point — Envoy, the WAF, ingress and the application — redacts door paths and never records a token. |
| Tenant ingress | nginx ingress plus Linkerd mTLS, installed by the tenant bootstrapper | TLS and DNS are provisioned per tenant. |
| Workload profiles | Restricted profile (`nuvolos-agent-runner`, applies at Controlled) and job profile (`nuvolos-job-runner`), each enforced by a ValidatingAdmissionPolicy that denies privileged, root, host-path and unlabelled pods, with optional Cilium denial of cloud metadata endpoints | Admission is the fail-closed control; the NetworkPolicy selectors rely on it. |
| Workload admission | A ValidatingAdmissionPolicy on `nv-apps` denies privileged containers, host paths and host namespaces for every workload at every level, except during a second-approved, time-boxed admission bypass (§10.3) | Storage is mounted by the platform's storage drivers in a system namespace, never by a privileged workload container. |

### 7.1 Network policy by level

| Level | Session and job egress |
| :--- | :--- |
| **Open** | Public internet, except private and cloud-metadata ranges. |
| **Controlled** | Default deny. DNS, platform APIs, the model gateway and the project's approved destinations only. Each destination is an entry in the project's egress ledger, with a reason and an expiry. Every entry needs the project's data owner and project owner approval, and the information asset owner's conditions or the controller representative's authorisation given by a third person. Three different people approve. The DNS resolver answers only for egress-ledger destinations. Packages and environments are not installed over the network at Controlled; they arrive as images built and checked in Open (§8). Both sit within the organisation's ceiling, which the `ORG_OVERSIGHT` duty holder sets. |
| **Locked** | Default deny. DNS through an internal-only resolver that refuses and logs external lookups, and a closed list of job-reachable platform APIs, none of which returns free text to the researcher. No internet and no model gateway. |
| **Enhanced** | As Locked, on a dedicated deployment. |

Ingress to workloads is limited to the ingress controller and Envoy. At
Controlled, agent runs use the restricted profile, which allows DNS for egress-ledger
destinations only, the platform API peers, the model gateway and approved destinations. The
asset-owner or controller-representative leg of egress approval always comes from a third person, neither the data owner nor the project owner.

### 7.2 Session channel verification

A Controlled session starts only on a channel whose server-side controls are
verified for the cluster class. A channel is verified when the class evidence
records each of its controls: clipboard copy-out and paste, file transfer,
download and print. KasmVNC carries these controls in the sidecar. A channel
without server-side controls is not offered at Controlled. The working-file
upload lane is a separate control set at Controlled: required checks, one audit
row per upload and a space policy (§7.5). Tabular files also need a direct-identifier scan and a declared purpose, and are capped at 10 MiB each under every policy. The inline review view of a
Controlled checker is rendered behind the same sidecar.

At start, the platform checks project state, admission (storage, network
policy, admission policy and profile), the channel's verified controls, and
node-pool visibility and pin, in that order, and records the image digest. Any
failure refuses the start with a typed reason and creates no workload.

### 7.3 Model gateway

At Controlled, every model call from a workload goes through the platform
model gateway. Each provider a project uses — for example OpenAI, Anthropic,
OpenRouter or a self-hosted endpoint — is an entry in the project's egress
ledger. Providers need the project's data owner and project owner approvals,
and either the information asset owner's conditions or the controller
representative's authorisation, given by a third person. Three different people approve. Both sit within
the organisation's ceiling, which the `ORG_OVERSIGHT` duty holder sets. Where the organisation has any space at Controlled or above, that duty is held apart from the organisation manager role (06 §8, invariant 27). External
model providers are off by default for any project that holds personal data, a recorded project attribute that the controller representative sets at set-up and that defaults to yes until set. The
gateway forwards only to approved providers. The gateway authenticates the
calling principal, applies the project's provider and budget policy, injects
provider credentials so they never enter the workload, and records each call's
metadata, prompt and response in the project's `logs` plane. The content of
those records needs a data-use grant; auditors and owners without one see
metadata only. The records are kept on the tenant's retention schedule. At Locked and Enhanced, workloads have
no model gateway route.

### 7.4 Privileged access register

Platform operators reach protected data only through break-glass in the
application or a privileged-access register grant on infrastructure. Inside a tenant, a platform operator performs only the closed list of acts in 06 §5.1, including onboarding bootstrap and recovery of an organisation manager (on the conditions in 06 §9: the deployment-agreement signatory's request is verified through a separate channel, every tenant contact is notified at once, and a 72-hour cooling-off applies, during which the recovered manager holds no authority), each with a named route, a record in the tenant's trail and tenant notice. Break-glass and privileged-access grants both need a ticket, a second approver, an expiry, a record and tenant notice. No person
holds standing privileged access to any part of the platform. Every privileged
path is granted on demand for a ticket, approved by a second person, limited in
time and recorded. The window for each grant is fixed (§11.6); a longer need is
a new request with a new second approval. At Enhanced, a grant that reaches
tenant data needs the `BREAK_GLASS_REVIEWER`'s approval before access, except under the emergency exception described below. At Locked the tenant may opt
in to the same approval. The `BREAK_GLASS_REVIEWER` takes no decision about
projects or data. At every level it can end a live grant. When a grant reaches
a tenant's data or the infrastructure that holds it, the tenant is notified and
the grant appears in its trail, exactly as for break-glass. A platform operator's countersign of another platform operator's request is an operations-plane act. It never replaces the tenant's approval: at Enhanced, and at Locked where the tenant has opted in, the `BREAK_GLASS_REVIEWER` approves before access, subject to the emergency exception described below.

**Protective freeze.** A platform operator can apply a protective freeze, which is an act on the 06 §5.1 closed list, with a second platform approver. It stops running work, revokes live links and applies the preservation hold. The tenant is notified at once. It expires after 24 hours unless the tenant declares an incident. It gives no decision power and no data access. While it lasts, the project is suspended and frozen as in §5.5.

**Emergency exception.** Where a grant needs the `BREAK_GLASS_REVIEWER`'s approval before access at Enhanced, a platform operator may act first under the recorded emergency exception (06 §6.5). The exception needs two platform approvers. The reviewer is notified at once. The window is 15 minutes, and only named operations are allowed. Each use is reviewed with the tenant within 24 hours. Every use is counted and logged on the verdict page (§10.3). The exception never covers a control bypass.

| Path | Control | Record |
| :--- | :--- | :--- |
| Impersonation in the application | Break-glass (§7): read and repair only; one target connection, one tenant, second approver, expiry; `BREAK_GLASS_REVIEWER` approval before access at Enhanced, unless the emergency exception applies | Tenant audit trail; tenant notice |
| Kubernetes API (parent, tenant clusters, dedicated deployments) | Single sign-on with MFA; short-lived credentials issued per grant; no static human kubeconfigs; at Enhanced, reviewer approval before access where the grant reaches tenant data, unless the emergency exception applies | Kubernetes audit log, shipped to the platform trail; tenant notice when the grant covers namespaces or volumes holding its data |
| Storage (Ceph, object storage, Azure Files) | Administrative credentials held in the deployment's key service (Azure Key Vault on Nuvolos-hosted deployments) and released per grant; no human mount outside a grant; at Enhanced, reviewer approval before access where the grant reaches tenant data, unless the emergency exception applies | Storage administration log and platform trail; tenant notice |
| Database (PostgreSQL) | A per-grant role with expiring credentials; every statement in the session logged; at Enhanced, reviewer approval before access where the grant reaches tenant data, unless the emergency exception applies | Database audit log and platform trail; tenant notice when tenant records are in scope |
| Central log store | Single sign-on; access to a tenant's index needs a grant; at Enhanced, reviewer approval before access where the grant reaches tenant data, unless the emergency exception applies | Query log and platform trail; tenant notice |
| Backups | A separate provider account; restore keys released from the deployment's key service per grant; at Enhanced, reviewer approval before access where the grant reaches tenant data, unless the emergency exception applies | Provider activity log and platform trail; tenant notice |
| Table store administration (Snowflake by default) | Single sign-on; administrative role per grant; at Enhanced, reviewer approval before access where the grant reaches tenant data, unless the emergency exception applies | Snowflake query history and platform trail; tenant notice |
| Key service (Azure Key Vault on Nuvolos-hosted deployments) | Access policy changes per grant, approved by a second person; at Enhanced, reviewer approval before access where the grant covers keys that protect tenant data, unless the emergency exception applies | Key service access log and platform trail; tenant notice when the grant covers keys that protect its data |
| Audit partition maintenance | The dedicated maintenance role that drops verified audit partitions (§5.3), granted on demand with a ticket, a second approver and an expiry | Database audit log and platform trail; tenant notice when tenant records are in scope |
| Operations tools (monitoring, alerting, Flower) | Single sign-on with MFA (§11.5) | Tool access log |
| CI/CD | No human privileged path; changes reach clusters only through the pipeline (§11.5) | Pipeline log |

### 7.5 Channel register

Every governed route in and out of a project is listed here. Pages 01–04 cite
this table rather than restating it.

| Route | Direction | Levels | Control | Record |
| :--- | :--- | :--- | :--- | :--- |
| Import airlock | In | Controlled and above | Per-request quarantine, required checks, custodian decision (a dataset-space data steward may request, never decide), publication of an immutable dataset version; read-only mount after the controller representative agrees access | Import request and audit trail |
| Working-file upload | In | Controlled only | Required checks: malware scan, and a file-type allow-list of common inspectable working formats (code, text, notebooks, tabular data, images and documents). Anything else is refused and goes through the import airlock. Per-space policy: `block` turns the lane off; `limit` (default) applies the 100 MiB per-file cap; `allow` applies the deployment's maximum file size. Tabular files also need a direct-identifier scan and a declared purpose, and are capped at 10 MiB each under every policy. Datasets must come through the import airlock; on this lane that is the user's obligation, backed by detection, not a block | One audit row per upload |
| Paste-in | In | Controlled only | Space policy; default `limit` at 1 KiB per paste | One clipboard audit row per attempt |
| Job input (`job_input`) | In: code and inputs | Locked and above | Per-request quarantine, job-input checks, one assigned checker; byte-for-byte approval | Job-input request and audit trail |
| Job secret (`secret_request` at Locked and above) | In: credentials | All levels | Assigned `secret` checker; never the creator, last editor or job runner. At Controlled the destination must be in the egress ledger; at Locked and above it must be an internal platform service | Secret request and audit trail |
| Output airlock and delivery link | Out | Controlled and above | Frozen manifest, coverage report, required checks, data-owner source approval, checker decision, separate release, single-use delivery link | Output request, receipts and audit trail |
| Job log (`job_log`) | Out | Controlled and above | Secret scan, range and size limits, checker decision | Job-log request and audit trail |
| Space-to-space transfer | Out of one space, into another | Controlled and above | Output airlock in the source space, including the statistical exception route (§9.1); the recipient is the destination's import quarantine | Both requests |
| Egress-ledger destination | Network | Controlled | Data owner and project owner approval, plus the information asset owner's conditions or the controller representative's authorisation from a third person, within the organisation's ceiling. There is no lighter class of destination, because outgoing requests can carry data. Software environments are not built over the network at Controlled: they are built and checked in Open and arrive as images (§8, Software environments and dry runs) | Ledger entry and egress records |
| Model gateway | Network | Controlled | Providers approved as egress-ledger destinations; off by default for projects holding personal data, a project attribute the controller representative sets (default "yes") | Call metadata, prompts and responses in the project's `logs` plane |

Residual channels, outside any control:

- screens can be photographed and content retyped;
- at Controlled, pasted content and uploaded working files enter without the
  import airlock's custodian decision (their checks are listed above);
- at Locked and Enhanced, output sizes, exit state and check outcomes reach
  the researcher before release, and so do output names when the space's
  output-name anonymisation flag is off;
- content sent to an approved egress destination or model provider is outside
  platform control once sent; the destination is approved, but what is sent
  is not checked;
- recipients keep the copies delivered to them.

Name resolution is not a residual channel: at Locked and Enhanced jobs use an
internal-only resolver that refuses and logs external lookups, and at
Controlled the resolver answers only for egress-ledger destinations (§7.1).
Jobs reach only the platform APIs on the closed list pre-agreed in the
deployment agreement, none of which returns free text to the researcher.

## 8. Interactive sessions and sidecars

A Controlled application is never served directly to the browser. The session
pod runs the application and an unprivileged sidecar named `x-sidecar`. The
application listens only inside the pod; the sidecar is the single control
point and the only part of the workload reachable through the platform
proxy. The spawner creates the Deployment, the Service and the NetworkPolicy. No
container in the pod is privileged; storage is mounted by the platform's
storage drivers.

Session delivery works in four steps:

1. The application runs in its own container. Applications that cannot run
   behind the sidecar are offered at Open only.
2. The sidecar renders web applications in an isolated browser and desktop
   applications in a desktop session, delivered over KasmVNC.
3. The sidecar streams the screen through the ingress and proxy. The backend
   mints the proxy cookie; the application address is never exposed.
4. Clipboard copy-out is always blocked, and it is on the never-bypassable list (§10.3). Paste follows the space's policy (a
   per-space ConfigMap in the workload namespace): `block`, `limit` or `allow`.
   The default is `limit`, at 1 KiB per paste. `allow` still respects the
   deployment's byte cap. Every clipboard and transfer attempt, allowed or
   refused, is recorded with direction, size and outcome, never content.

A session stops on user action, platform operator action, inactivity, budget,
revocation, suspension or close-out. Inactivity stops a session at the
inactivity interval in §11.6. Stopping updates the session record and removes the
workload.

**Software environments and dry runs.** At Controlled and above, nobody
builds a software environment interactively over the network. An environment
is built and tested in an Open space, then enters the TRE space as an image
through the software and image route: at Controlled the image manager's
security decision and the project-side approval admit it (06 §6.4). Code is
debugged the same way: dry runs on synthetic data, with full logs, run at Open
or Controlled. Locked and Enhanced stay tight-lipped: a failed job shows its
status lines and run record, and anything more leaves only through a `job_log`
output request.

**Session logs.** Session log content is visible only inside the running
session. Outside it, people see platform status lines only: start, stop, exit
state and size. Revoking a person's access stops their running Controlled sessions.

**Contained reviewer session.** At Locked and Enhanced, checkers review
staged output in a contained session: a sidecar-delivered desktop with the
request's staged content mounted read-only, paste-in blocked, no download and
no egress. Review access is recorded sight of the content under review, bound
to one request; it is not data access and needs no data-use grant. A custodian reviewing an import at Locked and above uses this session too (§9.3, step 3). Checkers and custodians may be guests from outside the tenant (06 §3); a guest uses the same review session and never gains data access. Each session is bound to one request and recorded as audit entries (start,
stop, files opened); the screen is not recorded.

## 9. Airlocks and custody

Airlocks are the governed routes for data entering and leaving a project.
Output and import airlocks share a vocabulary — request, manifest, checks,
decision, receipt — and each records every step in the audit trail.

Nuvolos ships a required baseline of checks for each level, and no one can
weaken it. A control bypass (§10.3) never reaches the airlock checks. Checkers are assigned by someone who holds no `EDITOR` or `BATCH_RESEARCHER` role in the space, except through the small-team route (06 §7.8), which is available at Controlled and Locked only. The data owner sets the uninspectable-output policy and the
disclosure thresholds for a project, and the project owner may propose them. The data owner also sets the output-name anonymisation flag per space (§6.3).
The disclosure threshold floor is 10: it can be raised, never lowered. The custodian adds dataset-specific import checks. Any change to
check configuration is a recorded configuration change under the governance
gates. Advisory checks inform the reviewer; they never block.

### 9.1 Output: decision and release are separate acts

1. **Submit.** `POST /airlock/v1/requests` accepts a request for a space at
   Controlled or above, in an `active` project, from a project member or from
   an agent acting within its sponsor's scope. Agents may submit requests;
   they never review, decide or release. An agent's sponsor counts as the requester when the agent requests. The platform freezes a manifest
   of the selected files with checksums, produces a coverage report of
   everything staged, runs the required checks for the request kind, and starts the output request long-stop, the 30-day limit after which an undecided output request expires. The required output checks are manifest integrity (checksums), a file-type allow-list (other types fall under the data owner's uninspectable-output policy), a malware scan, a secret and credential scan, statistical disclosure control on tabular outputs (a minimum cell threshold, with a floor of 10, plus dominance and differencing checks against the project's cumulative release history) and cleared outputs in any notebook. Model weights and fitted model objects are flagged and stay inside unless the uninspectable-output policy allows them; a failed or missing required check holds the request, except a failed statistical check (see below). A failed statistical check (threshold, dominance or differencing) sends the request to `in_review`, flagged "statistical check failed: exception required", and release stays blocked until the checker's rationale and the data owner's approval for that request are recorded. A check that did not run never passes. Malware, secret, integrity and file-type checks have no exception. Unselected staged files never block release and are never released. A coverage gap, which is a selected item that the coverage report does not cover, blocks release.
2. **Data-owner approval.** The space's `DATA_OWNER` approves the source,
   bound to the request fingerprint: one digest over the manifest checksums,
   the declared recipient and destination, the source dataset versions and, where the one-time code goes by text message, the recipient's phone number.
   Review can run in parallel; the approval is required for release.
3. **Checker review.** The assigned checker claims the request and reviews a
   read-only inline view of each manifest entry, recording progress. At
   Locked and Enhanced, two assigned checkers review independently, in the
   contained reviewer session where content needs it.
4. **Checker decision.** Each checker records `approve`, `return` or `reject`
   with reasons. A decision never mints a link. At Locked and Enhanced, both
   checkers must approve; a disagreement returns or rejects the request.
5. **Release.** `POST /airlock/v1/requests/<arid>/release` is a separate
   act, performed by the `DATA_OWNER` who approved the source or by a `RELEASE_AUTHORITY`
   holder. The requester never releases. Release passes the
   project-state gate, re-hashes the manifest, and requires a complete and
   fully reviewed manifest, no failed or missing required check (output checks
   block release; a flagged statistical check blocks it until the exception is recorded), no coverage gap, a current source approval bound to the
   request fingerprint and the space's level. It then mints one
   recipient-bound, single-use delivery link in the same transaction as the
   release event.
6. **Door.** A delivery link is a single-use capability URL, hashed at rest and
   redacted from logs. `HEAD` on `/airlock/v1/door/<token>` checks the link
   without spending it; `GET` claims it, commits, then streams. The one-time
   code is checked before the link is claimed. Delivery evidence is written after the stream completes. The token is hashed at rest, and every log point on the path redacts door
   paths. Redemption re-checks
   revocation, expiry, level, project state, source approval, fingerprint and
   manifest. Suspending a project, or applying a protective freeze, revokes its live links.

### 9.2 Door invariants

- One live link per request. The default lifetime is set in §11.6 and sits
  within the link ceiling (§11.6). Re-issue is a release-authority act on the same route,
  inside the re-issue window (§11.6), and is rate-limited.
- An external recipient is bound to a one-time code. At Controlled the code
  goes by email. At Locked and above it goes by text message by default, to a phone
  number recorded with the recipient when the release is requested; the number is part of the request fingerprint. An internal
  recipient is bound to their platform identity. The one-time code is
  checked before the link is claimed. Code attempts are counted in the database and rate-limited.
- A space-to-space transfer's recipient is the destination space's import
  quarantine, never a person's device. Migration of a dataset space to an
  Enhanced deployment follows its own migration procedure, not this route.
- The door is the only byte-returning endpoint exempt from the export gate,
  which is why it re-checks the manifest and fingerprint at redemption rather
  than trusting the release event.
- A dropped stream does not count as delivery. A recipient receipt records
  delivery time, recipient and the delivered fingerprint, and the delivery
  carries the release's handling conditions and expiry.

### 9.3 Import airlock

1. **Submit.** A project member or agent submits, in an `active` project, an import request naming a
   source: a platform snapshot, an upload, a URL or an object-store location.
   A snapshot of another space at Controlled or above can be named only after
   that space has released it through its output airlock. The platform copies
   the source into a per-request quarantine and freezes a manifest with
   checksums. A dataset-space data steward may submit an import request; the deciding custodian is never the steward.
2. **Checks.** The checks run on the quarantined bytes. The required import
   checks are a malware scan, a file-type allow-list with integrity checks
   (checksums, archive expansion and size limits), licence and terms recorded,
   and schema or metadata validation where the dataset defines one. A
   direct-identifier (PII) scan is advisory unless the dataset's conditions
   make it required. A failed or missing required check holds the request and
   blocks approval.
3. **Decision.** A `CUSTODIAN` who is not the requester approves, returns or
   rejects. Before deciding, the custodian sees the check results and checksums
   and may open the quarantined files. At Controlled the files open read-only in
   the quarantine viewer. At Locked and above they open only inside a contained
   review session, as checkers do. This is review access: no data-use grant, no
   copy-out, and every open is recorded. Project compute cannot reach quarantine.
   At Enhanced, imports work as at Locked, and the custodian and the admitting
   data owner are two different people.
4. **Publication.** At Controlled, and at Locked and above for a later version of an admitted dataset, the custodian's approval publishes an immutable dataset version, bound to the source digest. Publication is a single event in the dataset space. At Locked and above, a dataset new to a project is admitted to that project by the project's own data owner before its first mount and before any data-use grant there (new-dataset admission, per project); activating a Locked or Enhanced project requires admission of each dataset new to it. A later version of an admitted dataset goes to custodian approval and then publication, and admission repeats only when the asset-owner conditions have changed since the project's last admission. Conditions exist before the first
   mount; "no conditions" is an explicit recorded choice. Where the permitted data differs, use separate spaces; a shared area needs a live data-use grant for every dataset mounted in it. The information asset
   owner sets the conditions that apply to it. A change or revocation of
   conditions notifies the data owner and suspends dependent data-use grants and freezes affected instances pending custodian review,
   until the controller representative re-agrees. A project mounts the dataset
   read-only once the controller representative has agreed that project's
   access and the project is `active`.

Undecided import requests expire after 3 days by default, and the expiry pauses
while a request is `held` or `returned`, and while the project is frozen (§11.6). Quarantine is purged when the
import request reaches a terminal state.

### 9.4 Job airlock kinds

| Kind | Checker kind | Purpose |
| :--- | :--- | :--- |
| `job_output` | `export` | Job results a person or agent has staged to leave the project; reuses the output manifest and release flow. |
| `job_log` | `job_log` | Approved ranges of job process output; its own manifest and range rules. |
| `job_input` | `job_input` | Code and inputs, travelling through a per-request quarantine. Whole job input and image at Locked and Enhanced; approved byte for byte by one assigned checker. |
| `secret_request` | `secret` | A secret a job needs, decided by an assigned checker who is not the job runner. Approval activates the grant and mints no link. The airlock applies at Locked and above; at Open and Controlled the checker approves before submit. |

Each kind has required checks before a person decides. For `job_log`, the
required checks are a secret and credential scan and range and size limits,
with a direct-identifier scan advisory. For `job_input`, the image must be on
the approved, pinned list, the input bytes must match the snapshotted
selection, submitted code passes a malware scan, and declared packages must be
approved versions. For `secret_request` at Controlled, the secret's destination must be in
the project's egress ledger; at Locked and above, it must be an internal
platform service. An expiry must be set, and the secret is bound to one
project.

### 9.5 Request states

- **Output requests** (`export`, `job_output`, `job_log`): `submitted` →
  `checking` → `in_review` → `approved`, `returned` or `rejected`; then
  `approved` → `released` → `delivered`. An approved output request that is not
  released within the 7-day release window expires (`approved` → `expired`).
  At Locked and above, a request stays `in_review` until both checkers have
  decided. A request whose statistical check failed also sits in `in_review`, flagged "statistical check failed: exception required", until the checker's rationale and the data owner's approval are recorded.
- **Import requests**: `submitted` → `checking` → `in_review` →
  `approved`, `returned` or `rejected`; then `approved` → `published`.
- **Job input and secret requests**: `submitted` → `checking` →
  `in_review` → `approved`, `returned` or `rejected`.

Every request kind has the side states `held` (a required check failed or did
not run, other than a statistical check), `withdrawn` and `expired`. A held request can be rerun, returned or
withdrawn. It cannot be approved or rejected. A rerun, after the check is rerun or the
problem is fixed, returns it to `checking`. Undecided import requests expire after 3
days by default, and undecided output requests keep the 30-day long-stop
(§11.6). The display names are
Submitted, Checking, In review, Approved, Returned for changes, Rejected,
Released, Delivered, Published, Held, Withdrawn and Expired.

### 9.6 Airlock retention

Airlock and import records follow the retention rules in §5.3. Records are kept at
least as long as their audit rows. The reaper expires undecided output requests at the long-stop and undecided import requests at their expiry (§11.6). Other rows and staged bytes, except import quarantine, are purged at the end of the retention period, and each purge writes a purge record to the audit trail.

## 10. Audit, evidence and verdict

The audit trail is the table `audit.audit_event`, append-only through
triggers that refuse UPDATE, DELETE and TRUNCATE. Audit rows are hot in
PostgreSQL for 90 days, then move to a write-once, encrypted archive; retention
is set per event class (§5.3). Airlock and import records move to the archive
with their audit rows, so every receipt can still be rebuilt from it. One writer records every
event. State-changing events, such as grants, decisions, releases and level and state changes, are transactional: each is hash-chained inside the caller's transaction,
so a mutation and its audit row commit together or not at all. The other events are asynchronous: an
asynchronous event commits on its own session, a failed write raises an alert, and the class is reconciled daily against current state. Chains are scoped by organisation and region and serialised by a
transaction-scoped lock. A daily verifier recomputes every chain and records
the result, so a break in any chain is detected. Someone who can rewrite rows
and recompute the chain defeats this check. The trail is tamper-evident.

### 10.1 Coverage

Fourteen event classes are recorded, matching the list in
[04_for_compliance_and_legal.md](04_for_compliance_and_legal.md):

1. Authentication (sign-in, ingested from the identity provider).
2. Access-control changes.
3. Data access and egress, including dataset and instance open.
4. Invitations and requests.
5. Governance assignments.
6. Decisions.
7. Refusals and failures.
8. Level and enforcement changes.
9. Clipboard and transfer attempts.
10. Break-glass and privileged access.
11. Agent and machine actions, including runs and jobs.
12. Agreement changes.
13. Deletion and close-out.
14. Pauses and protective freezes.

Every class has a writer and a documented capture-start date.

### 10.2 Export and receipts

- Export runs daily as GPG-encrypted JSONL to the tenant's destination: a
  platform bucket, customer S3 or a customer-pull export. Customer credentials live in the
  deployment's key service (Azure Key Vault on Nuvolos-hosted deployments). A
  failed delivery raises an alert and retries. Export continues when
  verification fails, with the failed range flagged. Chain heads are published
  to the customer daily. The receiver checks that each chain head extends the
  last.
- Every tenant with a space at Controlled or above has a customer-owned
  destination or pulls the export itself. A platform bucket can be added, but
  it never counts as the off-platform copy. A customer-pull tenant counts as holding
  the off-platform copy only while its pulls are current: no pull for 7 days
  raises an alert to the tenant and shows on the verdict page.
- Decision receipts are rebuilt from the request, the decision event and the
  audit row. A disagreement between the three returns a conflict,
  never a partial receipt.

**Decision notes.** The free-text reason that a checker, approver or platform operator writes with a decision is stored outside the audit rows, in a separate note store. The audit row holds a reference to the note and a checksum of it. Each note is scanned before it is saved.

### 10.3 Verdict and deployment evidence

The verdict page shows one of six states per control per cluster class:
enforced, not enforced, not proven, not applicable, stale or re-sign pending. It also shows the
deployment's audit-chain mode. Among the controls it shows per class are edge
log redaction, the absence of privileged containers in `nv-apps`, and that no
operations tool is reachable from the internet. Missing evidence shows as
not proven, old evidence as stale. Only a signed-off evidence record can show a
control as enforced. An evidence record is signed off by two named people: the
platform operator's security lead and a second platform operator who did not
collect that evidence. At Enhanced, the reviewer of the
organisation that owns the project (its `BREAK_GLASS_REVIEWER`, customer-designated security contact) signs an
attestation of receipt on the evidence record as third signatory. It confirms
the tenant received and reviewed the record, not that the controls were
verified. Dedicated deployments can add independent assurance by an assessor the
customer chooses, and the verdict page shows when it was last done. The
`BREAK_GLASS_REVIEWER` is mandatory at Enhanced, and the attestation is due within 30 days of each sign-off; after that, the evidence counts as stale for that deployment.
A sign-off goes stale after 90 days. Stale evidence refuses new starts on the class and never shows as enforced.

A **material change** is a change to a component that the evidence record
lists as relevant to a control: binaries, environment variables, linking
parameters, data or code that the control depends on. Feeds that carry their
own freshness evidence, such as malware signatures and vulnerability
databases, are not material changes; their freshness is itself a monitored
control. A material change makes the class's sign-off stale. There is a 7-day
re-sign window after it (§11.6). During the window, work continues, the verdict
shows "re-sign pending" and an alert is raised. After it, stale evidence
refuses new starts on the class. Stale evidence never removes the placement of
running work and never suspends a project.

Placement uses the same evidence. An agent run or job is placed only on a
class whose egress and profile controls are proven in a signed-off evidence
record, with agent eligibility and a current placement check result, produced by the platform's placement preflight, that covers the
run and the class. A level is offered only on classes whose evidence record proves
that level's controls.

**Control bypass.** Only controls that the evidence record marks as
bypassable (for example the admission policy during an upgrade) may be
bypassed. A bypass is second-approved, time-boxed and tenant-notified; the
verdict shows the control as "not enforced" while it lasts and keeps a bypass
history per class. At Enhanced, and at Locked where the tenant opted in, a
bypass that could reach tenant data needs the `BREAK_GLASS_REVIEWER`'s approval
before it starts (§7.4). Never bypassable: the session copy-out block, airlock
checks, separation-of-duties checks, MFA, default-deny egress and the
reviewer's prior approval.

## 11. Deployment and operations

### 11.1 Charts and namespaces

| Chart | What it runs |
| :--- | :--- |
| `nv-backend` | Private API, workers, Flower (single sign-on with MFA, task arguments and results redacted), audit verify and export CronJobs, sweep scheduler, model gateway, ingress and HTTPRoute, TUS receiver and finalizer, job output and log volumes. |
| `nv-backend-init` | Redis broker, Redis store, go-informer, init job, tenant-bootstrapper RBAC and network policies. |
| `nv-public` | Public API. |
| `nv-apps` | Workload namespace: restricted and job service accounts and admission policies, per-level NetworkPolicies, priority classes and image-pull secrets. |

The namespaces are the release namespace (typically `nuvolos`) for the
backend, `nv-apps` for workloads, `envoy-gateway-system` for the gateway and
`nv-logging` for the session log store. Each deployment records its actual
values. PostgreSQL, Ceph, object storage, DNS and certificates, Envoy
Gateway, OpenSearch and tenant control planes are provisioned and monitored
alongside the charts; a deployment is healthy when its edge, storage, audit
and evidence checks pass, not when `helm install` succeeds.

### 11.2 Tenant clusters

A tenant cluster is a cozystack/Kamaji hosted control plane. The bootstrapper
brings it up through resumable stages: `talos_image → cluster →
workload_infra → restricted_profile → ingress_prereqs → storage → linkerd →
ingress_dns → gpu → verification`. The backend records each stage, the
restricted profile, the admission mechanism and `jobs_ready` only after the
stage's check succeeds; a failed check lowers the recorded state.

The backend reaches a tenant through a kubeconfig held in the deployment's key service and
fetched by workload identity. Tenant node
pools resync from the provider, and space placement then resolves the tenant
and its allowed pools.

### 11.3 Configuration

| Key | Effect |
| :--- | :--- |
| `COMPUTE_JOBS_ENABLED` | Turns on job submit for the deployment. Requires the job output and log roots and a `jobs_ready` tenant. |
| `JOB_POOL_QUEUE_MODE` | Per-pool `cap` or `kueue` (§6.4). |
| `JOB_POOL_CONCURRENCY_CAP` | Deployment-wide job slot ceiling. |
| `JOB_GPU_ALLOW_SET` | GPU models jobs may request. |
| `AIRLOCK_DOOR_BASE_URL` | Base URL for delivery links. Release refuses to build a link from any other host. |
| `AIRLOCK_RUN_OUTPUTS_ROOT`, `JOB_LOG_ROOT`, `JOB_LOG_STAGING_ROOT`, `JOB_OUTPUT_STAGING_ROOT`, `JOB_SELECTION_STAGING_ROOT` | Storage roots for job outputs, logs and input selections. Each is checked at boot when jobs are on; a missing root stops the process from starting. |
| `AUDIT_CHAIN_MODE` | `enforce` in every deployment; `off` exists for local development only. Shown on the verdict page. |
| `AUDIT_EXPORT_*` | Tenant export destination, GPG recipients and schedule. |
| `AUDIT_RETENTION_DAYS_BY_CLASS` | Retention per audit event class (§5.3). |

Close-out legal disposition is not a deployment setting. Each organisation or
project sets it as policy.

### 11.4 Operational cadence

- Audit verification daily at 02:17 UTC.
- Audit export runs daily after verification. It continues when verification fails, with the failed range flagged.
- TUS cleanup every five minutes.
- Airlock reaper, import reaper, retention purges, stuck-run sweep, job
  reconcile and the other sweeps on the shipped scheduler, with staleness
  alerts. Sweeps skip records under a preservation hold (§5.5).
- Restic prune as a scheduled maintenance task.

PostgreSQL runs highly available with point-in-time recovery. Both Redis
deployments run replicated with failover. Ceph and object storage run with
the replication and backup each class's evidence records.

### 11.5 Operations plane

The operations plane is governed like the control plane:

- **Tools.** Monitoring, alerting, Flower, the log-store console and every
  database or cache console are reachable only through single sign-on with
  MFA, never directly from the internet. Flower shows task names and states,
  with task arguments and results redacted.
- **Identities.** Every person uses their own identity; no administrative
  credential is shared between people, tools or environments. Staging and
  production have separate identity realms, separate credentials and separate
  key services (Azure Key Vault on Nuvolos-hosted deployments), and nothing issued in one is accepted in the other.
- **CI/CD.** Pipelines authenticate through federated workload identity and
  receive short-lived tokens scoped to the namespaces they deploy. No pipeline
  holds a long-lived credential or cluster-wide rights.
- **Service accounts.** Each platform component has its own service account
  with only the permissions it needs.
- **Alerting.** Named signals go to the on-call rota: a failed or late chain
  verification, any use of a privileged-access grant, an admission denial for
  a privileged container, a sign-in to an operations tool from an unexpected
  location, a deployment outside the pipeline, a failed audit export, a control switched off, a stalled review queue, unusual log-store queries and
  credential use from an unexpected source. An independent heartbeat alerts
  when the alert pipeline itself goes quiet.

### 11.6 Clocks


Every clock that sets a window, expiry or retention period is listed here; job cadences are in §11.4. "Fixed" values are
part of the design; "default" values can be set per tenant or deployment
within the stated limits.

| Clock | Value | Fixed or default |
| :--- | :--- | :--- |
| Output request long-stop (an undecided output request expires) | 30 days from submission | Fixed |
| Release window (an approved request expires unreleased) | 7 days from approval | Fixed |
| Re-issue window | 7 days from release | Fixed |
| Delivery link lifetime | 1 hour | Default |
| Link ceiling (latest moment a delivery link can be valid) | 30 days from submission | Fixed |
| Import request expiry (undecided) | 3 days; pauses while `held` or `returned` | Default; tenant may set 1–14 days |
| Quarantine purge | When the import request reaches a terminal state | Fixed |
| Emergency level raise | 72 hours, then the level holds and the project suspends | Fixed |
| Incident notice to the organisation | Within 24 hours of confirming that an incident affects it; the deployment agreement may shorten it | Fixed maximum |
| Guest access | Ends with the role or duty, and after 12 months unless renewed | Fixed maximum |
| Protective freeze | 24 hours, unless the tenant declares an incident | Fixed |
| Enhanced emergency exception review | Within 24 hours of the access | Fixed |
| Manager recovery cooling-off | 72 hours, during which tenant contacts can contest; the recovered manager holds no authority until it ends without a contest | Fixed |
| Break-glass and privileged-access window | 1 hour; 15 minutes at Enhanced | Fixed maximum |
| Evidence sign-off | Stale after 90 days, when new starts on the class are refused; a material change also makes it stale and opens a 7-day re-sign window | Fixed |
| Enhanced attestation of receipt | Due within 30 days of each sign-off | Fixed |
| Session logs | 14 days | Default; tenant may adjust |
| Job-log segments | 30 days | Default |
| TUS upload staging | 24 hours after completion | Default |
| Audit rows in the production database | 90 days, then the write-once archive | Fixed |
| Audit retention | 1, 3 or 7 years by event class, with a 1-year minimum | Minimum; tenant may extend |
| Agent key | Open: 30 days maximum. Controlled: 12 hours, minted from the sponsor's MFA sign-in and renewed through workload identity | Fixed maximum |
| MFA-bound personal API key (Controlled and above) | 12 hours | Fixed maximum |
| Revocation cache bound (API and agent keys) | 60 seconds | Fixed |
| Proxy session cookie | 12 hours | Default |
| Customer-pull export staleness alert | 7 days without a pull | Fixed |
| SATRE pack review | Security-lead review within the last 90 days | Fixed |
| Inactivity stop | 6 h research; 1 h scaled and student; 0.5 h prestarted scaled app; up to 24 h where the space allows a longer inactivity limit | Default |

While a project is suspended, the output request long-stop, the release window, the re-issue window and the import request expiry pause; the link ceiling does not (06 §7.3).

## 12. End-to-end flows

**Gate coverage.** `assert_protected_work_allowed` guards application start,
file write, TUS upload, instance creation, import submit, export submit,
release, promote, run submit, job submit, snapshot, copy and clone. The door
re-checks project state at redemption.

```mermaid
flowchart LR
  S["Requester stages files"] --> SUB["Submit<br/>frozen manifest, coverage report, checks"]
  SUB --> CH["Assigned checker(s)<br/>read-only review"]
  SUB --> OA["Source approval by DATA_OWNER<br/>bound to request fingerprint"]
  CH --> DEC{"Checker decision<br/>L2/L3: both approve"}
  DEC -- "return or reject" --> NO["No release"]
  DEC -- "approve" --> REL{"Separate release act<br/>approving DATA_OWNER or<br/>RELEASE_AUTHORITY holder"}
  OA --> REL
  REL -- "refused: bytes changed,<br/>blocking check, project state" --> NO
  REL -- "link minted" --> DOOR["Single-use delivery link"]
  DOOR --> DEL["Recipient redeems once"]
  DEL --> EVD["Delivery evidence<br/>and recipient receipt"]
```

### 12.1 Create a project and start a Controlled session

1. A browser reaches Envoy Gateway, then the private API. An identity-provider
   JWT (Auth0 on Nuvolos-hosted deployments), or a personal API key minted from
   an MFA sign-in at Controlled and above, resolves the connection.
2. Route authorisation checks multi-factor sign-in, the instance role (or `BATCH_RESEARCHER` for jobs),
   the person's data-use grant and the project-state gate. The project must be
   `active` before a mount or session starts. For a personal API key,
   it also checks that the key was minted from an MFA sign-in.
3. The start path checks admission (storage, network policy, admission policy
   and profile), the channel's verified controls, and node-pool visibility
   and pin, and records the image digest.
4. The spawner creates the Deployment, Service and NetworkPolicy in `nv-apps`
   on the parent or tenant, mounts the instance volume and sidecar, and
   records the session.
5. The informer reports Deployment and Pod status. The browser reaches the
   application only through the sidecar and proxy.
6. The session stops on user action, platform operator action, inactivity,
   budget, revocation, suspension or close-out. A refused start creates no object; a failed pod
   is reported and never retried without a new request.

### 12.2 Upload through TUS

1. The client creates an upload. The receiver asks the backend to authorise
   each request against the upload's identity.
2. Bytes land only in the restricted staging volume. The receiver never
   mounts instance storage.
3. On completion, the finalizer moves the bytes into instance storage (Open, and Controlled once the working-file checks in §7.5 pass) or into an import quarantine (an import request), and updates the manifest.
4. Cleanup retires cancelled and expired batches; completed batches are kept
   for 24 hours.
5. A full staging volume or a refused authorisation returns an error to the
   client. A stale finalizer resumes from the trusted manifest.

### 12.3 Snapshot and backup

1. A snapshot request passes the project-state gate and the restic migration
   check.
2. The platform creates a CephFS subvolume snapshot and, when the space has
   tables, a Snowflake clone with a metadata rescan.
3. Auto-snapshot policies run on their own schedule.
4. A backup resolves the restic target and its key (per-organisation, or per-project at Enhanced) and runs
   restic.
5. Snapshot deletion removes the Ceph snapshot and volume; restic prune runs
   on its maintenance schedule.
6. A running migration refuses snapshot, delete and start. A restic failure
   keeps the record for retry. A table-clone failure rolls back the Snowflake
   side.

### 12.4 Submit and observe a job

1. A person uses `/orgs/<oid>/jobs`; an agent uses `/v1/jobs`. The job passes
   pause, matrix, level, project-state, pool, placement and cap submit checks.
2. At Locked and Enhanced, the job input and image are approved through
   `job_input`; secrets through `secret_request`.
3. The platform resolves and freezes the target: `COMPUTE_JOB` pool, node
   pool, pricing and placement verdict.
4. Submit writes the run, spec, attempt and dispatch intent in one
   transaction. A job over the pool cap waits as `MINTED`.
5. The executor creates the per-run Secret and the `batch/v1` Job with the
   job profile on the resolved cluster.
6. Informer events, direct Job reads and the reconcile sweep keep the record
   current; the budget wall and wall time stop runaway jobs.
7. At the terminal state, outputs land in the job's output area and logs in
   segments; spend is settled and the Secret is removed. At Locked and
   Enhanced, `BATCH_RESEARCHER` promotes outputs by name (the platform-assigned anonymised name where the output-name flag is on). At Controlled, a
   person promotes them. At Controlled and above, output and log requests are
   separate steps a person or agent takes afterwards.

### 12.5 Release through the output airlock

The flow diagram above is this sequence. The rules at release:

- Any byte change after approval invalidates the approval; release
  re-hashes and refuses.
- A missing source approval, an unreviewed manifest entry, a coverage gap or a
  required check that failed or did not run refuses release. A statistical check that failed refuses release until the checker's rationale and the data owner's approval are recorded (§9.1).
- A suspended or closed project refuses release, and suspension revokes live
  links. A `closing` project releases only under the wind-down condition that
  its approved close-out records. That condition exists only when close-out was
  requested from `active`. A `closing` project entered from `suspended` releases
  nothing.
- A dropped stream is not delivery. Re-issue is a new act by a release
  authority, within the re-issue window (§11.6). A timeout never releases.
- The recipient never sees a link before the release act, and the requester
  never releases their own request.

### 12.6 Close out

1. A project writer requests close-out from `active` or `suspended`, also under
   an expired or terminated agreement, and records a disposition for each of the
   eight planes and for the keys. A pending output request blocks the request, so every output request is submitted before close-out is requested.
2. The custodian and the platform operator sign each row, attesting the plan,
   before approval.
3. An independent project approver approves. At Enhanced, approval also needs a
   second authorisation. The approval records the wind-down condition and,
   where policy requires one, a close-out legal disposition. A
   rejected approval returns the project to its prior state.
4. The `CLOSEOUT_EXECUTOR` revokes space roles, data-bearing grants and agent
   keys, stops sessions, runs and jobs, and carries out each disposition. It revokes its own grant last, at deletion. Shared-mode home folders are never cleaned up. A
   failed execution stays in `closing`, is recorded and is retried.
   Organisation-scoped access that reaches the space is listed for the
   organisation manager to resolve.
5. Each plane and each step is verified, with one recorded check per plane and
   per step. The project becomes `closed` when every check passes.
6. The executor deletes the closed space. Decider ≠ executor, and decider ≠
   delete actor.

## 13. Failure behaviour

| Failure | Behaviour |
| :--- | :--- |
| PostgreSQL unavailable | The API and workers stop accepting mutations. A transactional audit write that cannot commit aborts the mutation with it, so no transactional event changes state without evidence. |
| Redis failover | Brokering and caches move to the replica. During the switch, rate limits run in process memory and enqueues retry. Running work continues. |
| Informer down | Sessions keep running. Job observation continues through direct reads and the reconcile sweep; a live Job is never declared lost because the informer is silent. |
| Tenant API unreachable | Dispatch and observation pause for that tenant. A cluster outage is never read as a lost Job. |
| Door base URL missing | Release refuses rather than build a link from an unapproved host. |
| Storage root missing | A jobs-enabled process refuses to start. |
| Channel controls unverified | A Controlled start on that channel is refused. Working-file upload is governed by its own required checks and space policy (§7.5). |
| Class evidence not proven | Placement of agent work and of the level's workloads on that class is refused. Evidence still stale after the re-sign window (§10.3) refuses new starts on the class; running work keeps its placement and the project is not suspended. |
| Staging full | The TUS receiver refuses new writes; finalizer backlog delays visibility but never writes outside staging. |
| Sweep late | The scheduler alerts; reconciliation resumes on the next run. |
| Chain verification fails | The verifier records the failure and alerts on-call. The verdict page shows the chain as failed. Export continues, with the failed range flagged. |
| Identity provider down | No new sign-ins; running sessions continue until their cookie expires. Platform operators fall back to a two-person emergency credential, used only by platform operators: it is split between two named people, neither can use it alone, and any use alerts on-call and is recorded. |
| Alerting silent | An independent heartbeat alerts when the alert pipeline stops reporting. |
| Cluster credential compromised | Revoke through the identity provider and the deployment's key service (Azure Key Vault on Nuvolos-hosted deployments), rotate every key and credential the cluster could read, and declare an incident. A compromised cluster can use workload identity until it is revoked. An organisation manager or the `BREAK_GLASS_REVIEWER` declares the incident. Affected tenants are notified, and their projects are suspended where the incident reaches their data. The hosting operator notifies the organisation within 24 hours of confirming that an incident affects it. The deployment agreement may shorten that period but not lengthen it (04, Incident notice). |

## 14. Design boundaries

The infrastructure is built for governed research on shared or dedicated
Kubernetes. It does not provide air-gapped operation, confidential computing,
remote attestation of workloads, or erasure of copies already delivered to a
recipient. Platform operators run the infrastructure, and the hosting operator for each deployment is set out in the roles-by-deployment table in 04. Platform operator access to tenant data goes
through break-glass, which is read and repair only, and through the
privileged-access register (§7.4): granted on demand, approved by a second
person (at Enhanced, by the `BREAK_GLASS_REVIEWER` before access, unless the emergency exception in §7.4 applies),
time-limited, recorded and notified to the tenant. It is controlled, not technically impossible.
These boundaries hold at every level.

Residual channels are always listed in §7.5, which also holds the governed routes. Screens can be photographed and content retyped. Where a space allows paste into a session, pasted content enters
without an import check. Content sent to an approved model provider or egress
destination is outside platform control once sent; the platform records what
was sent and where. Name resolution is not a residual channel: at Controlled the resolver answers only for egress-ledger destinations, and at Locked and Enhanced an internal-only resolver refuses and logs external lookups (§7.1). Output sizes, exit state and check outcomes at Locked and Enhanced, and output names when the output-name anonymisation flag is off, reach the researcher before release. Recipients keep the copies delivered to them.
