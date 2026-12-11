# The role and authority system

This page is the reference for who may act in a Nuvolos Trusted Research
Environment (TRE), at which scope, and with which authority. It describes the
roles, capabilities, assignments and decision records that the platform
enforces, the project-state gate those actions pass through, and the
separation-of-duties rules that bind them.

The page is written to stand alone. References such as `[01]` point to the
sibling guides: [01 Start here](01_start_here.md),
[02 For project teams](02_for_project_teams.md),
[04 For compliance and legal](04_for_compliance_and_legal.md) and
[05 Glossary](05_glossary.md). Companion infrastructure page:
[07 Infrastructure](07_infrastructure.md).

## 1. Status and how to read this page

### Release availability

This release offers **Open (L0)** and **Controlled (L1)** only. **Locked (L2)**
and **Enhanced (L3)** are target-state: they are not offered, cannot be
selected, and cannot be stored. Every L2/L3 cell below is a target statement,
not a shipped capability. The same rule applies to researcher batch mode,
contained reviewer sessions, L2/L3 dual control, import intake and checks,
published dataset versions, per-plane key custody and full retention control.
`[01]` states the release limit; `[02]` and `[04]` repeat it in their own
sections.

The machine-readable deployment profile records `tiers` as `partial` and both
`l2_l3` and `batch_mode` as `not_in_release`. A deployment statement is the
authority for what that deployment actually enforces.

### Status labels

| Label | Meaning on this page |
| :--- | :--- |
| **Current** | Enforced by shipped backend code at the stated pin, and consistent with the released guides. |
| **Partial** | A route, table or record exists and is exercised, but the end-to-end capability described for the level is incomplete, deployment-gated, or disabled by default. |
| **Target** | Target model from `[01]`/`[02]`/`[04]`/`[05]`; no tier, table, route or enforcement exists at this pin. |

A row marked **Current** is current at Open and/or Controlled even when its
Locked and Enhanced cells are **Target**. A row marked **Partial** has shipped
evidence for part of the capability. A row marked **Target** has no shipped
enforcement for the level in question.

### Cell values and evidence

Matrix cells use only these values:

- **Yes** — allowed for that level, subject to the stated scope and state.
- **No** — refused for that level.
- **Conditional** — allowed only when the condition in the cell holds.
- **Target** — target-state only; not offered in this release.

Code is the enforcement authority. The sibling guides are the user-facing
contract. Where a guide and code disagree, this page names the disagreement in
the gap section rather than presenting the guide's wording as enforcement.
Code references use `BE` for the backend checkout at pin `2cd1210`, `FE` for
the frontend at pin `28095ac`, and repository-relative paths. Line ranges are
anchors, not API stability. Design documents are used only for target wording;
they are not evidence of enforcement.

## 2. Subjects, scopes and authority kinds

### Subjects

Authority is always attached to a subject, at an exact scope. The subject
types are not interchangeable.

| Subject | What it is | What it may do | Evidence |
| :--- | :--- | :--- | :--- |
| **Person** | A live, undeleted human connection (`ucid`) in the tenant. | Hold roles, capabilities and governance assignments; accept grants; make decisions. Every TRE grant target must resolve to a live human tenant member; checkers must be tenant members. | `BE app/core/airlock/checkers.py:165-241`; `BE app/core/authorization/tre_roles.py:760-930` |
| **Connection** | The authenticated session a person acts through. | Carry the person's authority. When a delegation or impersonation is active, the **effective identity** and the **real actor** are recorded separately. Separation checks test both. | `BE app/core/authorization/separation.py:205-255`; `[04]` audit fields |
| **Principal** | A non-human workload identity: agent, run principal, service or machine-to-machine (`m2m`). | Act only within the scope and policy of its sponsor or owner. A principal never approves, checks, promotes, signs, releases, decides custody or executes closeout, even if it holds a capability. | `BE app/core/airlock/access.py:33-120`; `BE app/core/closeout.py:460-482`; `[05]` agent, run principal |
| **Sponsor** | A named human accountable for an agent. | Creates, scopes and revokes the agent. | `BE app/core/airlock/access.py:33-120`; `BE app/core/authorization/separation.py:205-255` |

### Scopes

Every role, capability and assignment is exact-scope. A role at one scope
never satisfies a predicate at another scope.

| Scope | What it contains | Authority boundary |
| :--- | :--- | :--- |
| **Platform** | The deployment and its operator surfaces. | `User.is_sysadmin` is an operator flag, not a tenant role. It reaches internal routes, grant/revoke authority, platform audit, checker assignment and break-glass; it is never checker eligibility and never a tenant data grant. |
| **Organisation** | The administrative container for a customer. | Org roles administer the organisation. They do not approve dataset access, and they do not become space or instance roles. `AUDITOR`/`GUARDIAN` and `ORG_OVERSIGHT` are org-scoped TRE or governance assignments. |
| **Space** | One project or one dataset space. A TRE project is one space; a dataset space is a curated data asset, not a working environment. | The space carries the protection level. Space roles and space capabilities are exact-space. `DATA_OWNER`, `CUSTODIAN`, `PROJECT_OWNER`, `PROJECT_MANAGER`, `RELEASE_AUTHORITY`, `CLOSEOUT_EXECUTOR`, `MEMBERSHIP_ADMIN`, `WORKSPACE_LIFECYCLE` and `ROSTER_VIEW` resolve here; `RESOURCE_ADMIN` is exact space or organisation. |
| **Instance** | A work area inside a space, holding files and applications. | Instance `EDITOR`, `VIEWER` and `OBSERVER` control work in that instance. An instance is not a security boundary and never approves data or output. |
| **Resource pool** | The resource and budget container for compute. | Resource-pool `MANAGER` administers the pool and may read pool job inventory. It gains no project data access. |

Data decisions have their own scopes: a dataset version, a request
fingerprint, a data plane, a recipient and a close-out disposition row. A
role at org or space scope never substitutes for a decision at data scope.

### Role, capability and decision

| Authority kind | What it is | What it does not do | Evidence |
| :--- | :--- | :--- | :--- |
| **Role** | An assignment kind at an exact scope: legacy org role, explicit space administrator, instance role, resource-pool manager, or one of six scoped TRE roles (`AUDITOR`, `GUARDIAN`, `DATA_OWNER`, `CUSTODIAN`, `PROJECT_OWNER`, `PROJECT_MANAGER`). | A role is not another role. A TRE role never satisfies a legacy org `MANAGER` or explicit space `SPACE_ADMIN` check. Holding an admin or oversight role is not data access. | `BE app/model/tre_role.py:28-41,64-70`; `BE app/core/authorization/tre_roles.py:505-560`; `BE app/core/authorization/space_roles.py:187-210` |
| **Capability** | A named, exact-scope authority: `MEMBERSHIP_ADMIN`, `WORKSPACE_LIFECYCLE`, `ROSTER_VIEW`, `RESOURCE_ADMIN`, `RELEASE_AUTHORITY`, `CLOSEOUT_EXECUTOR`, `LEGAL_METADATA_READ` or `ORG_OVERSIGHT`. | A capability never resolves to an instance editor role or to dataset access. It is not minted by holding a title. New rows are pending until the named holder accepts. | `BE app/core/authorization/capabilities.py:25-68,370-430` |
| **Decision** | A recorded human outcome: approve, return for changes or reject, with a reason and scope. | A decision does not create legal authority, does not prove the decision was lawful, and does not by itself release anything. | `[04]` lifecycle and request states; `[05]` decision |
| **Checker assignment** | A space-scoped duty row naming a human to review one request kind. It is not a TRE role. | Assignment does not make an ineligible person eligible, does not grant release authority and does not grant data access outside the review view. | `BE app/core/airlock/checkers.py:165-330,551-581`; `[05]` checker |

### The separation in one picture

```mermaid
flowchart TB
    P["Person or workload principal"] --> S["Exact scope"]
    S --> R["Role: assignment kind"]
    S --> C["Capability: named authority"]
    S --> K["Checker assignment: review duty"]
    R --> A["Permitted action"]
    C --> A
    K --> D["Human disclosure decision"]
    D -->|"canonical: separate authority"| L["Separate release authority"]
    L --> T["Delivery to named recipient"]
    W["Agent, run or service"] --> A
    W -.->|"never decides"| D
```

The diagram makes three separations explicit: a capability is not data
access, a canonical checker decision does not release, and a workload
principal never decides. The legacy `decision=release` alias is the narrow
exception: it approves and releases in one transaction only when the caller
also holds release authority.

## 3. Protection levels

Each level adds controls to the one below it. This release offers Open and
Controlled only; the Locked and Enhanced columns are target-state. Open is
ordinary Nuvolos and is not a TRE; it is listed to show the boundary. `[01]`
gives the full level table; the summary here is the role-relevant part.

| Level | Status | Intended mode | Sessions and data paths | Outputs and imports | Agents and network |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Open (L0)** | **Current** | Ordinary Nuvolos, no TRE assurance. | Ordinary interactive sessions; a space administrator inherits editor rights. | Ordinary downloads, links and exports; no TRE airlock. | Ordinary platform egress and agent use, with no TRE assurance. |
| **Controlled (L1)** | **Current** | Interactive research with governed import and export. | Covered applications through the remote-desktop sidecar; explicit instance roles; no editor derivation from a space-admin row. | Output airlock with a frozen manifest, one assigned checker, data-owner source approval and recipient-bound delivery (email/OTP-bound external, identity-bound internal). Import is an evidence-only custody record over an existing snapshot. | Agents with their own identity and a named sponsor; outbound internet is not blocked by default; an approved-destination policy is target-state. |
| **Locked (L2)** | **Target** | Batch-only analysis of sensitive data. | No interactive researcher session; contained reviewer session for checkers only. | Import airlock with data-owner approval; two independent checkers who both approve; neither releases. | No direct internet and no outside model or API calls; no runtime agents; AI/ML batch jobs where approved software permits. |
| **Enhanced (L3)** | **Target** | Locked plus dedicated placement and tighter operations. | As Locked. | As Locked, with separate custodian and data-owner import decisions and tighter release disposition. | As Locked, with dedicated deployment and tighter operator access. |

### What the release can store

The ladder is design intent, not a selectable setting in this release:

- `SpaceTier` has two values, `OPEN` and `CONTROLLED`; the database CHECK
  accepts only `open` and `controlled`; the capability matrix `TIERS` has two
  entries; the frontend renders only those two. `BE app/model/space.py:120-135`;
  `BE migrations/versions/nv2026110202_space_tier.py:48-53`;
  `BE app/core/capability_matrix.py:37`; `FE src/utils/spaceTier.js:1-60`.
- `locked` and `sealed` are internal target names only. The user-facing names
  are **Locked (L2)** and **Enhanced (L3)**. Neither name is a database value.
- A level goes up with re-approval. It never goes down in place. A move down
  needs a new space at the lower level and a governed migration of approved
  material only. `[01]` limits; `[02]` change a project's level.
- A deployment must not claim L2/L3 role behaviour until the tier exists, a
  deliberate migration adds its matrix rows and readiness gate, and the
  deployment profile records the capability. Until then, every L2/L3 row on
  this page is a specification.

## 4. Role catalogue

The catalogue distinguishes legacy and platform assignments, scoped TRE roles,
governance assignments, checker assignments, workload principals and
capabilities. A person may hold several, but each is evaluated on its own and
the stricter rule applies to every sensitive action.

### 4.1 Legacy and platform roles

| Role or assignment | Scope | Granted by | Authority actually enforced | Status | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Platform sysadmin** | Platform | `User.is_sysadmin` operator flag; no tenant-facing grant route | Internal tier routes; TRE role grants/revokes; platform audit view; checker **assignment** authority; break-glass; not a checker eligibility source; receipts deliberately exclude sysadmin | **Current** | `BE app/core/authorization/tre_roles.py:519-560`; `BE app/core/airlock/checkers.py:165-241,551-581`; `BE app/core/airlock/access.py:285-305` |
| **Organisation `MANAGER`** | Organisation | Legacy `org_role` row | Legacy org-role writes; TRE role and capability grants; project, tier and closeout approval; audit and governance reads; checker assignment; many stored procedures treat it as substitution authority | **Current** | `BE app/core/authorization/tre_roles.py:505-535`; `BE app/core/authorization/project_authority.py:219-345`; `BE app/core/airlock/checkers.py:551-581` |
| **Organisation `FACULTY` / `AFFILIATED` / `MEMBER`** | Organisation | Legacy `org_role` row | Not labels only: accepted by `/orgs/<oid>/jobs` routes; `MANAGER` or `FACULTY` may create a space through `POST /orgs/<oid>/spaces`; `FACULTY` receives `ROSTER_VIEW` on research-space fan-out; manager fan-out receives the data-free capability set. No data access by itself. | **Current** | `BE app/controller/org_controller.py:1249-1259`; `BE app/controller/jobs_controller.py:49-56,96-310`; `BE app/core/authorization/capabilities.py:99-112` |
| **Space `SPACE_ADMIN`** (explicit row) | Space | Legacy space-role assignment | Open only: confers editor and the open admin bundle. At Controlled: not editor and not membership/lifecycle authority, but retains residual administrative reach: project/roster read, checker assignment, closeout delete and custody-import creation. | **Partial** | `BE app/core/authorization/space_roles.py:187-210,234-260`; `BE app/core/authorization/tre_roles.py:415-499`; `BE app/core/authorization/project_authority.py:169-188,277-303`; `BE app/core/authorization/roster.py:110-140`; `BE app/core/custody/common.py:482-523` |
| **Instance `EDITOR`** | Instance | Instance-role route or invitation | Start applications; file write, upload, copy and clone; human run and job submit. Required at every TRE level for interactive write. | **Current** | `BE app/model/instance_role.py`; `BE app/core/runs/job_service.py:414-447`; `BE app/core/tre/gates.py:22-53` |
| **Instance `VIEWER` / `OBSERVER`** | Instance | Instance-role route or invitation | Read access. Not a write or checker authority. | **Current** | `BE app/model/instance_role.py`; `BE app/core/airlock/checkers.py:165-241` |
| **Resource-pool `MANAGER`** | Resource pool | Sysadmin direct grant, pool invitation, or account-manager shortcut | Pool reporting, users, invitations, resource administration within the pool and pool job inventory (`GET /resource_pools/<rpid>/jobs`). Inherited ancestor managers resolve. | **Current** | `BE app/core/authorization/resource_pool.py:428-470`; `BE app/controller/jobs_controller.py:366-375` |
| **Account manager** | Platform | `AccountManagerRole` row; no production writer route found | Account surfaces and the resource-pool shortcut. | **Partial** | `BE app/core/authorization/account_manager.py:9-18,52-59`; `BE app/core/test_utils.py:121` |
| **Image manager** | Global, organisation or space | Sysadmin `POST /image_manager_roles`; catalogue coverage checked | Image catalogue and link administration within the covered scope. No data access. Backend only; no frontend. | **Current** | `BE app/controller/image_controller.py:265-310,1020-1068` |

### 4.2 Scoped TRE and governance roles

| Role | Scope | Granted by | What it decides or does | What it never does | Status | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TRE `AUDITOR` / `GUARDIAN`** | Organisation | Explicit org-scoped TRE grant; holder acceptance required | Read-only tenant evidence: audit, governance, roster and request metadata; `GUARDIAN` only for break-glass ledger review. | Edit, decide, or gain data access. An `AUDITOR` does not review the break-glass ledger; a `GUARDIAN` is not the DPO. | **Current** | `BE app/model/tre_role.py:28-41,64-70`; `BE app/core/authorization/audit_viewer.py:62-91`; `BE app/core/authorization/roster.py:110-170`; `BE app/core/break_glass/tenant_ledger.py:454-469` |
| **TRE `DATA_OWNER`** | Space | Explicit space-scoped TRE grant; holder acceptance required | Source approval for export bound to the exact request fingerprint; dataset-version approve, conditions and revoke; may nominate `RELEASE_AUTHORITY`; set the uninspectable-release policy; tier request; project read. | Approve their own request; source-approve an export they requested; approve a dataset version they created. | **Current** | `BE app/core/custody/owner_approval.py:326-390`; `BE app/core/custody/dataset_versions.py:510-530`; `BE app/core/authorization/project_authority.py:472-484`; `BE app/controller/space_controller.py:2306-2330` |
| **TRE `CUSTODIAN`** | Space | Explicit space-scoped TRE grant; holder acceptance required | Import custody decision; custody writer; tier request. | Occupy the export source-approval slot or the dataset-version approval slot; decide an import they requested. | **Current** | `BE app/core/custody/imports.py:993-1023`; `BE app/core/custody/owner_approval.py:326-350`; `BE app/core/custody/dataset_versions.py:510-530` |
| **TRE `PROJECT_OWNER`** | Space | Explicit grant or nomination; holder acceptance required | Project write, submit and closeout request; project, tier and closeout approval when not requester; nominate a `PROJECT_MANAGER`; set the uninspectable-release policy; project read. Owner nomination needs a recorded oversight basis. | Approve their own request; approve their own access or export. | **Current** | `BE app/core/authorization/project_authority.py:206-275,472-503`; `BE app/core/project_lifecycle.py:1731-1807,1981-2131` |
| **TRE `PROJECT_MANAGER`** | Space | Explicit grant or nomination; holder acceptance required | Project write, submit, suspend, resume and closeout request. | Approve, invite or change roles on its own authority; widen its own scope. | **Current** | `BE app/core/authorization/project_authority.py:206-233`; `BE app/core/project_lifecycle.py:1522-1535,1981-2131` |
| **Governance `DPO` / `LEGAL_REVIEWER`** | Organisation, or an exact space/project scope for non-oversight duties | Nomination by an organisation manager or sysadmin; identity-bound holder acceptance; time-bounded | Acceptance activates `LEGAL_METADATA_READ` at the scope. A space-scoped legal reviewer records the project `legal_condition` and closeout `closeout_legal` decisions where deployment policy requires it (default off); an org-scoped assignment grants org metadata read, not checkpoint recording. Metadata only. | Access data; approve a project, import, export, tier or closeout; substitute for a legal decision engine. | **Current** | `BE app/core/authorization/tre_roles.py:44-56,1320-1480`; `BE app/controller/space_controller.py:3028-3065`; `BE app/core/project_lifecycle.py:1205-1215` |
| **Governance `ORG_OVERSIGHT`** | Organisation; deployment-wide duty | Nomination plus identity-bound acceptance | Activates `ORG_OVERSIGHT`: project, tier and closeout approval within the org; legal metadata read when at the owning org. | Read audit or governance evidence; edit records; decide outside the assigned scope. | **Current** | `BE app/core/authorization/tre_roles.py:44-56,1130-1190`; `BE app/core/authorization/project_authority.py:88-150,219-275`; `BE app/core/authorization/audit_viewer.py:44-103` |

### 4.3 Checker assignment and workload principals

| Subject | Scope | How created | Authority | Limits | Status | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Airlock checker** | Space assignment, not a TRE role | `MEMBERSHIP_ADMIN`, organisation `MANAGER`, explicit space-admin row, or sysadmin; assignment is direct and not acceptance-gated | Review, claim, reassign and decide one airlock request kind. | Eligibility requires an active space or organisation role in the tenant; the sysadmin flag is not eligibility. Cannot be author, submitter, sponsor, run principal or machine. An assigner may not assign their own person. | **Current** | `BE app/core/airlock/checkers.py:165-330,551-581`; `BE app/core/airlock/sod.py:181-216` |
| **Agent principal / sponsor** | Agent, with a named human sponsor | Agent creation by the sponsor | The agent can submit output, import and job requests where policy allows. The sponsor is accountable for the agent. | The agent never approves, checks, promotes, signs, releases or acts as custodian. A sponsor cannot check its agent's output. | **Current** | `BE app/core/airlock/access.py:33-120`; `BE app/core/authorization/separation.py:205-255`; `BE app/core/runs/job_service.py:462-500` |
| **Run principal / service / m2m** | Workload or machine | Workload identity | Decides nothing. May be refused at airlock, custody, closeout and role surfaces. | A run principal is a protected identity in checker separation. A machine cannot execute closeout or make an airlock decision or release. | **Current** | `BE app/core/airlock/sod.py:58-138,181-216`; `BE app/core/closeout.py:460-482` |

### 4.4 Capabilities

Capabilities are exact-scope authority, never data access. The current kernel
has eight values. Only two can be minted through the generic space capability
route; the others come from space creation, fan-out, governance acceptance,
migration or the organisation-manager predicate.

| Capability | Scope | How granted | What it buys | Status | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`MEMBERSHIP_ADMIN`** | Exact space | Research-space creation set; organisation-manager fan-out; legacy migration. Not minted by the generic space route. | Membership, invitations and role changes; checker assignment. | **Current** | `BE app/core/authorization/capabilities.py:41-68`; `BE app/core/authorization/tre_roles.py:415-445` |
| **`WORKSPACE_LIFECYCLE`** | Exact space | Research-space creation set; organisation-manager substitution. Not minted by the generic space route. | Empty-instance creation and lifecycle. | **Current** | `BE app/core/authorization/capabilities.py:41-68`; `BE app/core/authorization/tre_roles.py:441-488` |
| **`ROSTER_VIEW`** | Exact space | Research-space creation set; `FACULTY` fan-out. Not minted by the generic space route. | Redacted roster and effective-access read, including organisation roles that grant access only. | **Current** | `BE app/core/authorization/capabilities.py:99-112`; `BE app/core/authorization/roster.py:110-170` |
| **`RESOURCE_ADMIN`** | Exact space or organisation | Migration, backfill or organisation-manager substitution. Not minted by the generic space route. | Resource administration within the approved envelope. | **Current** | `BE app/core/authorization/tre_roles.py:473-496`; `BE app/core/authorization/capabilities.py:41-58` |
| **`RELEASE_AUTHORITY`** | Exact space only | Generic `POST /spaces/<sid>/capabilities`; nominator must be a live human `DATA_OWNER` at the same space; holder accepts; self-grant refused. | Release of checker-approved output, only with a current data-owner approval matching the request fingerprint. | **Current** | `BE app/controller/space_controller.py:2469-2520`; `BE app/core/airlock/access.py:165-235`; `BE app/core/airlock/decide.py:242-305` |
| **`CLOSEOUT_EXECUTOR`** | Exact space | Generic `POST /spaces/<sid>/capabilities` by an organisation manager or exact-space `MEMBERSHIP_ADMIN`; holder accepts; self-grant refused. | Human-only closeout execution and delete authority. Cannot be the closeout decider or manage grants. | **Current** | `BE app/core/authorization/capabilities.py:41-58`; `BE app/controller/space_controller.py:2469-2520`; `BE app/core/closeout.py:460-482` |
| **`LEGAL_METADATA_READ`** | Exact organisation or space | Governance-assignment acceptance (`DPO` or `LEGAL_REVIEWER`). Not minted by the generic space route. | Agreement and request metadata. Legal checkpoint recording is exact-space only; an org-scope grant reads metadata but records no checkpoint. Never bytes or audit rows. | **Current** | `BE app/core/authorization/tre_roles.py:44-56,1320-1480`; `BE app/core/authorization/project_authority.py:94-129,506-519` |
| **`ORG_OVERSIGHT`** | Exact organisation | Governance-assignment acceptance. Not minted by the generic space route. | Organisation oversight, project/tier/closeout approval, and legal metadata at the owning org. Not an audit viewer. | **Current** | `BE app/core/authorization/tre_roles.py:44-56,1130-1190`; `BE app/core/authorization/project_authority.py:88-150,219-275` |

Grant facts that apply to every capability:

- New grants are **pending** until the named holder accepts. An unaccepted row
  never authorizes. `BE app/core/authorization/capabilities.py:370-430`.
- A capability never resolves to an instance editor and never grants dataset
  access. `BE app/core/authorization/capabilities.py:25-68`.
- `RELEASE_AUTHORITY` is valid only when the nominator was a live human
  `DATA_OWNER` at the same space. An admin-minted or pre-existing row that
  lacks that basis is invalid. `BE app/core/airlock/access.py:165-235`;
  `BE app/core/airlock/decide.py:242-305`.
- No organisation-scope `RELEASE_AUTHORITY` is honoured. `_release_authority_scopes()`
  returns space scopes only, and `release_grant_has_data_owner_basis()` rejects
  non-space rows. `BE app/core/airlock/access.py:200-235`.
- Self-grant is refused at person level, including a second login or an
  impersonated session. The target must be a live human tenant member.
  `BE app/core/authorization/tre_roles.py:760-930,1380-1430`;
  `BE app/controller/space_controller.py:2495-2520`.

## 5. Capability matrices

Each matrix reads across the four levels. Row status describes the strongest
shipped evidence: **Current** for Open and/or Controlled, **Partial** for a
shipped record whose end-to-end level capability is incomplete, and **Target**
for a capability with no enforcement at this pin. Locked and Enhanced cells
are target statements regardless of row status. Instance write and upload,
TRE role/capability/governance administration, and software, network, key and
deployment controls are covered in §3, §4, §6 and §8 rather than as separate
four-level rows.

### 5.1 Membership and access administration

| Action or boundary | Open (L0) | Controlled (L1) | Locked (L2) target | Enhanced (L3) target | Row status | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Read instance content | **Yes** — explicit viewer/observer, or editor derived from the space-admin row | **Yes** — explicit viewer/observer; no editor derivation from the space-admin row | **Target** — no researcher interactive session; checker read in a contained session | **Target** — as Locked | **Current** | `BE app/core/authorization/space_roles.py:187-210`; `BE app/core/tre/gates.py:22-53`; `[01]` levels |
| Create an empty instance | **Yes** — space-admin row, `WORKSPACE_LIFECYCLE` or organisation manager | **Conditional** — `WORKSPACE_LIFECYCLE` or organisation manager; space-admin row excluded | **Target** — bounded technical administration | **Target** — bounded technical administration, separated from project management | **Current** | `BE app/core/authorization/tre_roles.py:441-499`; `[02]` permissions matrix |
| Invite a person and record acceptance | **Yes** — space-admin row, `MEMBERSHIP_ADMIN` or organisation manager | **Conditional** — `MEMBERSHIP_ADMIN` or organisation manager; space-admin row excluded; identity-bound acceptance | **Target** — bounded membership administration | **Target** — as Locked; proposed widening grants need a second authorization | **Current** | `BE app/core/authorization/tre_roles.py:415-445`; `[02]` invitation lifecycle |
| Change or revoke a space or instance role | **Yes** — space-admin row, `MEMBERSHIP_ADMIN` or organisation manager | **Conditional** — `MEMBERSHIP_ADMIN` or organisation manager; invitation flow; explicit role discovery on revocation | **Target** — bounded role administration | **Target** — as Locked | **Current** | `BE app/core/authorization/tre_roles.py:409-438`; `BE app/core/authorization/space_roles.py:234-260`; `[04]` effective access |
| View roster and effective access | **Yes** — space-admin row, `ROSTER_VIEW`, organisation manager/auditor/guardian or sysadmin | **Conditional** — `ROSTER_VIEW`, organisation manager/auditor/guardian, or a live space TRE role; the space-admin row retains a residual roster read | **Target** — as Controlled, with tighter evidence | **Target** — as Locked | **Current** | `BE app/core/authorization/roster.py:110-170`; `BE app/core/authorization/project_authority.py:169-188`; `[02]` review access |
| Assign one checker | **Yes** — `MEMBERSHIP_ADMIN`, organisation manager, explicit space-admin row or sysadmin; not self | **Conditional** — the same assigners; eligibility is live tenant membership, not the operator flag; not self | **Target** — assignment of two distinct checkers | **Target** — as Locked | **Current** | `BE app/core/airlock/checkers.py:165-330,551-581`; `[02]` checker independence |
| Two-checker dual control | **No** — not a TRE level | **No** — one decision per request | **Target** — two independent checkers, both approve; one approval releases nothing | **Target** — as Locked | **Target** | `[02]` L1 vs L2/L3; `[05]` checker |
| Resource-pool administration | **Yes** — resource-pool `MANAGER`; pool job inventory is live | **Yes** — resource-pool `MANAGER`; pool job inventory is live | **Target** — pool administration and inventory | **Target** — as Locked | **Current** | `BE app/core/authorization/resource_pool.py:428-470`; `BE app/controller/jobs_controller.py:366-384` |
| Image catalogue administration | **Conditional** — sysadmin grant, scope-checked | **Conditional** — sysadmin grant, scope-checked | **Target** — as Controlled | **Target** — as Locked | **Current** | `BE app/controller/image_controller.py:265-310,1020-1068` |
| Account and wallet management | **Conditional** — account-manager row | **Conditional** — account-manager row; no production writer route found | **Target** — same, with a governed grant route | **Target** — as Locked | **Partial** | `BE app/core/authorization/account_manager.py:9-18,52-59`; `BE app/core/test_utils.py:121` |
| Space-admin catch-all at a TRE level | **Yes** — full open admin bundle, including editor | **Conditional** — no editor and no membership/lifecycle authority; residual project/roster read, checker assignment, closeout delete and custody-import creation | **Target** — retired or explicitly bounded | **Target** — as Locked, without residual data-adjacent authority | **Partial** | `BE app/core/authorization/space_roles.py:187-210`; `BE app/core/airlock/checkers.py:551-581`; `BE app/core/authorization/project_authority.py:169-188,277-303`; `BE app/core/custody/common.py:482-523` |

The last row is the honest limit of the current Controlled model. The explicit
space-admin row is not "administrative history only": it keeps several
administrative paths. They are listed here rather than hidden. A deployment
that claims the row is fully retired must remove those predicates or record
the residual as an accepted gap.

### 5.2 Project lifecycle and governance

| Action or boundary | Open (L0) | Controlled (L1) | Locked (L2) target | Enhanced (L3) target | Row status | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Create and bootstrap a project space | **Yes** — create a space: organisation `MANAGER` or `FACULTY`; bootstrap the project record: live `PROJECT_OWNER`, `ORG_OVERSIGHT`, organisation manager or sysadmin | **Yes** — the same split: creation is `MANAGER`/`FACULTY`; bootstrap is the project approver; creating the space grants no project-data access | **Target** — profile constraints apply | **Target** — as Locked | **Current** | `BE app/controller/org_controller.py:1249-1259`; `BE app/controller/space_controller.py:2846-2861`; `BE app/core/authorization/project_authority.py:219-239,628-642`; `[02]` set up a project |
| Edit purpose and terms; submit the project | **Yes** — `PROJECT_OWNER` or `PROJECT_MANAGER`; organisation manager or sysadmin | **Yes** — the same writers; edit before submission, submit only from `draft` | **Target** — same, with L2/L3 profile constraints | **Target** — as Locked | **Current** | `BE app/core/authorization/project_authority.py:206-275`; `[04]` project lifecycle |
| Approve or reject project activation | **Yes** — live `PROJECT_OWNER` who is not the submitter, `ORG_OVERSIGHT`, organisation manager or sysadmin | **Yes** — the same independent approver; purpose, owner, agreement, dataset and readiness decisions required | **Target** — same independence | **Target** — as Locked | **Current** | `BE app/core/project_lifecycle.py:1276-1425`; `[02]` deployed approval |
| Suspend or resume a project | **Yes** — project writer, organisation manager or sysadmin; suspend only from `active`; resume from `suspended` only with a recorded independent `resume` decision | **Yes** — the same authorities and conditions; the writer executes the recorded `resume` decision | **Target** — same | **Target** — as Locked | **Current** | `BE app/core/project_lifecycle.py:1522-1535,1981-2131`; `[04]` lifecycle states |
| Nominate and accept a project owner or manager | **Yes** — `PROJECT_OWNER` or `ORG_OVERSIGHT` nominates; the named holder accepts; owner nomination needs an oversight basis | **Yes** — the same nomination and acceptance; the title alone creates no release authority | **Target** — same, with L3 separation of technical administration | **Target** — as Locked | **Current** | `BE app/core/project_lifecycle.py:1731-1807`; `[04]` roles and SoD |
| Record an agreement version and signatory | **Yes** — authorised recorder; append-only version row | **Yes** — the same; a change on a submitted or active project reopens review | **Target** — same, with deployment legal policy | **Target** — as Locked | **Current** | `[04]` agreements and signatories |
| Request a tier raise | **Yes** — project owner, manager, data owner, custodian, space-admin row or organisation manager; project must be `submitted` or `active` | **No** — a controlled space is already the top offered level; L2/L3 request is target-only | **Target** — raise from Controlled with re-attestation and security decisions | **Target** — as Locked, with placement confirmation | **Current** | `BE app/core/tier_requests.py:70-73,307-360`; `[02]` change a project's level |
| Decide a tier raise | **Conditional** — only for an `active` project; requester cannot decide; re-attestation, security and standing-export preflight first | **No** — no L2/L3 target exists in the schema | **Target** — project approver or `WORKSPACE_LIFECYCLE` holder | **Target** — as Locked | **Current** | `BE app/core/tier_requests.py:650-675,760-830`; `[04]` governance gates |
| Emergency tier change | **Conditional** — create is sysadmin-only through the internal/CLI route and requires an `active` project; distinct named second approver; approve requires the named second approver and has no route-level sysadmin guard; expiry | **No** — an already controlled space is refused; emergency raises an Open space only | **Target** — same, tightened | **Target** — scoped and dual-authorised | **Partial** | `BE app/controller/space_controller.py:4150-4174,4191-4215`; `BE app/core/tier_requests.py:413-419,627-633`; `[04]` break-glass limits |
| Record a legal checkpoint or DPO advice | **Yes** — checkpoint recording requires exact-space `LEGAL_METADATA_READ`; an org-scope grant reads metadata only; bounded advice; where deployment policy requires it, default off | **Yes** — the same; a space-scoped legal reviewer records legal and closeout-legal decisions where policy requires it | **Target** — legal disposition decisions where policy requires | **Target** — as Locked | **Current** | `BE app/core/authorization/project_authority.py:94-129,506-519`; `BE app/core/project_lifecycle.py:1205-1215`; `[04]` duties |
| Request close-out | **Yes** — a project writer; the same close-out record; no tier gate; project `active` or `suspended` and an effective agreement | **Yes** — project writer, from `active` or `suspended`, records a per-plane disposition and requests close-out; no tier gate | **Target** — owner/data-owner/legal dispositions | **Target** — as Locked | **Current** | `BE app/core/project_lifecycle.py:1981-2052`; `[02]` close out a project |
| Approve close-out | **Yes** — distinct project approver, not the requester; all eight disposition rows required; legal review when deployment policy requires it | **Yes** — a distinct project approver, not the requester; approval refused until all eight disposition rows exist and, when `TRE_CLOSEOUT_LEGAL_REVIEW_REQUIRED` is on, a satisfying `closeout_legal` decision | **Target** — owner/data-owner/legal disposition decisions | **Target** — as Locked | **Current** | `BE app/core/project_lifecycle.py:2055-2147,1205-1215`; `[04]` close-out dispositions |
| Execute close-out | **Yes** — human `CLOSEOUT_EXECUTOR`, not the decider; revokes space-scoped role and data-bearing capability grants and scoped agent keys; reports organisation roles, human API keys and retained governance grants as residual evidence; stops applications/sessions; open runs stop only with operator/sysadmin authority, otherwise the workload check fails and the project stays `closing`; records checks | **Yes** — human `CLOSEOUT_EXECUTOR`, not the decider; the same scoped revocation, residual reporting and run-stop condition | **Target** — same human-only execution | **Target** — as Locked | **Current** | `BE app/core/closeout.py:341-366,369-405,407-443,460-482,636-655,814-837,860-940`; `[02]` close out |
| Delete a closed space | **Conditional** — if a project row exists (every bootstrapped research space), project `closed`, close-out state `approved` and phase `executed`; only a no-project Open space is deletable on authority alone; space-admin row or `CLOSEOUT_EXECUTOR` | **Conditional** — project `closed`, close-out state `approved` and phase `executed`; space-admin row or `CLOSEOUT_EXECUTOR`; delete actor cannot be the decider | **Target** — same, with L2/L3 disposition | **Target** — as Locked | **Current** | `BE app/core/authorization/project_authority.py:277-303`; `BE app/core/project_lifecycle.py:2235-2286,2322-2377`; `BE app/core/org.py:769-780`; `[02]` close out |

### 5.3 Data ingress, egress and copies

| Action or boundary | Open (L0) | Controlled (L1) | Locked (L2) target | Enhanced (L3) target | Row status | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Data import or integration | **Yes** — ordinary platform routes; this row does not describe instance file upload, which remains an editor action | **No** — governed import and integration are refused: cross-space import before any decision, same-space intake while intake is unavailable; instance file upload by an editor remains | **Target** — only through the import airlock | **Target** — as Locked | **Partial** | `[01]` import airlock status; `[02]` not executable in this release |
| Submit an import custody request | **No** — no TRE custody gate | **Conditional** — evidence-only request over an existing, live, non-development platform snapshot | **Target** — full import airlock request | **Target** — as Locked | **Partial** | `BE app/core/custody/imports.py:993-1023`; `[02]` as a data custodian |
| Decide an import custody request | **No** — no TRE custody gate | **Conditional** — `DATA_OWNER` or `CUSTODIAN`; non-requester human; agent, m2m and service refused; no check engine runs | **Target** — data-owner approval for new datasets | **Target** — separate custodian and data-owner decisions | **Partial** | `BE app/core/custody/imports.py:993-1023`; `[02]` decide the request |
| Approve a dataset version | **No** — no TRE version record | **Conditional** — exact-space `DATA_OWNER`; creator/requester and machine refused; one decision-only version record bound to the snapshot and request digest | **Target** — immutable published version with conditions | **Target** — as Locked, with separate owner decision | **Partial** | `BE app/core/custody/dataset_versions.py:510-530`; `[02]` versions |
| Quarantine, run checks, publish and mount imported data | **No** — ordinary uploads only | **No** — intake, checks and publication are not in this release | **Target** — per-request quarantine, configured checks, failed or missing check blocks approval | **Target** — as Locked, with immutable versions and read-only mounts | **Target** | `[01]` import airlock status; `[02]` target model |
| Submit an output request and freeze a manifest | **No TRE airlock** — ordinary downloads and links | **Conditional** — staging, frozen selected-item manifest with checksums, check report; checks are advisory at submit, but a required `fail` or `not_performed` result blocks release with `check_not_performed`; submission does not release | **Target** — staged batch output reviewed in a contained session | **Target** — as Locked | **Current** | `BE app/core/airlock/service.py:730`; `BE app/controller/airlock_controller.py:2202-2250`; `BE app/core/airlock/decide.py:448-488`; `BE app/core/airlock/checks.py:1-10`; `[02]` as an output checker; `[04]` release sequence |
| Source-approve an export | **No** — no owner gate on ordinary downloads | **Conditional** — exact-space `DATA_OWNER`; current approval bound to the exact request fingerprint; custodian approval rejected as requiring re-approval | **Target** — owner or delegate, not a checker | **Target** — as Locked, with separate data-owner disposition | **Current** | `BE app/core/custody/owner_approval.py:225-240,326-390`; `BE app/core/airlock/decide.py:400-430` |
| Record one checker disclosure decision | **No** — no TRE airlock | **Conditional** — one assigned, eligible, independent checker; read-only inline content view; canonical approve/return/reject mints no link; legacy `decision=release` approves and releases in the same transaction only when the caller also holds release authority and is not the source approver | **Target** — two independent checkers, both approve | **Target** — as Locked | **Current** | `BE app/core/airlock/checkers.py:165-330`; `BE app/core/airlock/decide.py:1-16`; `BE app/controller/airlock_controller.py:3671-3735`; `[02]` L1 vs L2/L3 |
| Release and deliver approved output | **No** — ordinary downloads | **Conditional** — data owner or effective `RELEASE_AUTHORITY`; current fingerprint approval; blocking `fail` or `not_performed` check results refuse release with `check_not_performed`; requester never releases; canonical checker decisions mint no link, while legacy `decision=release` is an approve-and-release alias that only succeeds when the caller also holds release authority; the deciding checker may not also be the source approver; single-use recipient-bound link (email/OTP-bound external, identity-bound internal) | **Target** — neither checker may release; owner or delegate releases | **Target** — as Locked | **Current** | `BE app/core/airlock/decide.py:242-305,448-488,530-700`; `BE app/core/airlock/checks.py:1-10`; `BE app/controller/airlock_controller.py:2780-2840,3671-3735`; `[02]` release and delivery |
| Set the uninspectable-output policy | **No** — not applicable | **Conditional** — backend-only default deny; only a live `PROJECT_OWNER` or `DATA_OWNER` at the exact space may set it; no frontend control | **Target** — policy survives; contained review | **Target** — as Locked | **Partial** | `BE app/model/tre_project.py:204-210`; `BE app/core/airlock/checker_content.py:406-465`; `BE app/controller/space_controller.py:2916-2935`; `[02]` as an output checker |
| Copy or transfer across a space boundary | **Yes** — ordinary platform copy | **No** — copy out of a Controlled space is refused; transfer into a Controlled destination is refused before any import decision; same-space copy does not cross a boundary | **Target** — two-decision source-export and destination-import route | **Target** — as Locked | **Current** | `BE app/core/tre/gates.py:22-53`; `[01]` one project, one space; `[02]` not executable |
| Clone or snapshot within the project | **Yes** — ordinary platform routes | **Conditional** — same-space copy is not a boundary crossing; protected `copy_space` and `clone_file` still pass the project-state gate | **Target** — as Controlled, with batch output staging | **Target** — as Locked | **Current** | `BE app/core/tre/gates.py:22-53`; `[01]` one project, one space |
| Approve a whole job input (JOB IN) | **No** — no job-input gate | **No** — job-input kind exists, but generic job-kind submit is default-disabled and no producer route is wired | **Target** — approver who is not requester, sponsor or runner; a one-byte or image change invalidates the approval | **Target** — as Locked | **Target** | `BE app/core/airlock/kinds.py:15-53`; `BE app/controller/airlock_controller.py:2259-2269`; `[02]` target model |
| Pre-approve a job secret | **Conditional** — the grant route is live; approver must be a space editor or owner and not the secret creator or last editor | **Conditional** — the same live route; controlled jobs require a live bound pre-approval before submit | **Target** — import and secret airlock | **Target** — as Locked | **Current** | `BE app/controller/jobs_controller.py:96-123`; `BE app/core/runs/job_secrets.py:229-265` |

### 5.4 Sessions, compute and agents

| Action or boundary | Open (L0) | Controlled (L1) | Locked (L2) target | Enhanced (L3) target | Row status | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Start an interactive application | **Yes** — instance `EDITOR` | **Conditional** — instance `EDITOR`, project `active`, all three `KASMVNC_POLICY_VERIFIED_SPIKES` tokens (`mount_precedence`, `cut_text_size`, `dlp_schema`), the started channel covered or explicitly declared uncovered, and file-transfer/download/print attestations for that channel; otherwise the start is refused | **Target** — no researcher interactive session | **Target** — as Locked | **Current** | `BE app/core/spawner.py:2119-2128`; `BE app/core/spawners/kasmvnc_policy.py:78-80,150-187,461-560`; `BE flask_default_variables.yaml:93,105,113`; `[01]` remote-desktop sidecar |
| Session clipboard and transfer controls | **No** — ordinary sessions carry no TRE assurance | **Conditional** — KasmVNC copy-out blocked by default, capped mode only by explicit space policy; paste follows `block`/`limit`/`allow`; Guacamole and direct web-IDE channels uncovered; deployment attestation required | **Target** — contained reviewer session with paste-in blocked and no download | **Target** — as Locked | **Partial** | `BE app/core/spawners/kasmvnc_policy.py:42-55,502-528`; `BE flask_default_variables.yaml:113`; `[01]` session controls; `[04]` L1 session controls |
| Submit a human command run | **Yes** — instance `EDITOR`; legacy project gate | **Conditional** — instance `EDITOR`, project `active`, pause and tier gates | **Target** — no interactive researcher run | **Target** — as Locked | **Current** | `BE app/core/runs/service.py:1386-1425`; `[01]` remote-desktop sidecar |
| Submit a human batch job | **Conditional** — feature flag off by default; organisation role plus exact instance `EDITOR`; pause, matrix, tier, pool, placement and capability gates | **Conditional** — the same; controlled does not widen editor through an admin row; **no project-state gate today** | **Target** — batch-only work on approved, pinned software with import and output airlocks | **Target** — as Locked, with placement confirmation | **Partial** | `BE app/controller/jobs_controller.py:127-375`; `BE app/controller/api/jobs_v1.py:47-189`; `BE app/core/runs/job_service.py:85,686-706`; `BE flask_default_variables.yaml:745`; `[01]` batch at Locked |
| Submit an agent run | **No** — agents are Controlled-only and refused by the tier gate | **Conditional** — agent principal with mission and sponsor, instance `EDITOR`, project `active`, pause and tier gates | **Target** — no runtime agents | **Target** — as Locked | **Current** | `BE app/core/runs/service.py:1386-1425`; `BE app/core/airlock/access.py:33-120`; `[01]` AI and agents |
| Submit an agent job | **Conditional** — feature flag off by default; agent scope and mission plus `assert_agent_may`; the open tier is allowed by the job tier gate | **Conditional** — the same; named-member rule reached through the editor role; pause gate | **Target** — no runtime agents | **Target** — as Locked | **Partial** | `BE app/controller/api/jobs_v1.py:47-189`; `BE app/core/runs/job_service.py:828-945`; `BE flask_default_variables.yaml:745` |
| Read, list or cancel a job; read receipts and logs | **Yes** — live; organisation role and viewer scope; process logs are not a general read; submit and mint remain gated | **Yes** — the same live reads; controlled log release uses the `job_log` airlock; submit and mint remain gated | **Target** — batch run record and contained reviewer session | **Target** — as Locked | **Current** | `BE app/controller/jobs_controller.py:164-290`; `BE app/controller/api/jobs_v1.py:80-208`; `BE app/core/airlock/kinds.py:15-53`; `[02]` deployment limits |
| Promote a run output | **No TRE promotion** — ordinary file operations | **Conditional** — human-only promotion of exact selected outputs; never automatic; the agent principal cannot promote a folder | **Target** — batch output staging for review | **Target** — as Locked | **Current** | `BE app/core/airlock/access.py:33-120`; `BE app/core/tre/gates.py:22-53`; `[05]` promotion |
| Contained reviewer session | **No** — not a TRE level | **No** — checkers use an ordinary project session behind the sidecar | **Target** — checker-only interactive session, paste blocked, no download, logged | **Target** — as Locked | **Target** | `[01]` levels; `[02]` L1 vs L2/L3; `[05]` contained reviewer session |
| Pause or stop automated work | **Yes** — operator or administrator pause for one principal, organisation or deployment | **Yes** — the same; pause refuses new submissions and dispatches; a running step stops only through a separate action | **Target** — same, tighter operator scope | **Target** — as Locked | **Current** | `BE app/core/agent_pause.py:68-145`; `BE app/core/runs/job_service.py:394-410`; `[04]` incident response; `[05]` pause |
| Dedicated placement and capacity | **Yes** — ordinary platform clusters, pools and node pools | **Yes** — ordinary shared-cluster placement with per-deployment evidence | **Target** — isolated storage and approved placement | **Target** — dedicated deployment, tighter operator access and per-plane key custody | **Current** | `[01]` levels; `[02]` resources and budgets; `[04]` shared responsibility |

### 5.5 Evidence, audit, roster and operator access

| Action or boundary | Open (L0) | Controlled (L1) | Locked (L2) target | Enhanced (L3) target | Row status | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Read the organisation audit trail | **Yes** — organisation manager, `AUDITOR`, `GUARDIAN` or sysadmin | **Conditional** — `AUDITOR`, `GUARDIAN`, organisation manager or sysadmin; per-organisation, never a cross-tenant union | **Target** — same tenant evidence scopes | **Target** — same, with tighter deployment evidence | **Current** | `BE app/core/authorization/audit_viewer.py:62-91`; `[04]` audit trail |
| Read the governance view | **Yes** — organisation manager, `AUDITOR`, `GUARDIAN` or sysadmin | **Conditional** — organisation manager, `AUDITOR`, `GUARDIAN` or sysadmin; `ORG_OVERSIGHT` is not consulted here | **Target** — same | **Target** — same | **Current** | `BE app/core/authorization/governance_viewer.py:54-73`; `[04]` roles and SoD |
| Read a space audit slice or roster | **Yes** — space-admin row, organisation manager/auditor/guardian or sysadmin | **Conditional** — space-admin row, organisation manager/auditor/guardian, live space TRE role, `ROSTER_VIEW` or sysadmin | **Target** — same, with tighter evidence | **Target** — same | **Current** | `BE app/core/authorization/roster.py:110-170`; `[02]` review access |
| Read a decision receipt | **No TRE receipt** — ordinary records only | **Conditional** — the requester sees the full receipt; a tenant auditor or manager sees the tenant projection, without recipient email; sysadmin excluded; foreign caller gets not-found | **Target** — same projection, with L2/L3 decision detail | **Target** — as Locked | **Partial** | `BE app/core/airlock/access.py:285-305`; `[04]` evidence you can expect |
| Read legal metadata | **Conditional** — `LEGAL_METADATA_READ` at the exact org or space, or owning-org `ORG_OVERSIGHT`; metadata only; checkpoint recording requires exact-space `LEGAL_METADATA_READ` | **Conditional** — the same; an org-scope grant reads metadata but records no checkpoint; never bytes or audit rows | **Target** — same | **Target** — same | **Current** | `BE app/core/authorization/project_authority.py:94-129,506-519`; `[04]` duties |
| Request and approve break-glass access | **Conditional** — sysadmin request; second approver who is not the requester; ticket, target connection, scope and expiry | **Conditional** — one named tenant connection; operator inherits the target's reach; tenant notice; recorded; not operator-blind | **Target** — as Controlled, tightened | **Target** — scoped, time-limited and dual-authorised; still not operator-blind | **Partial** | `BE app/controller/break_glass_controller.py:106-330`; `[01]` break-glass status; `[04]` operator access |
| Read a break-glass acknowledgement or contest | **Conditional** — tenant manager or `GUARDIAN` reviews the ledger | **Conditional** — the same; a contest alerts support and does not revoke access; delivery is recorded as partial or failed, never as sent | **Target** — as Controlled | **Target** — as Locked | **Current** | `BE app/controller/break_glass_controller.py:106-330`; `[04]` operator access |
| Read the platform operator trail | **Conditional** — sysadmin only | **Conditional** — sysadmin may read one named organisation's trail under operator scope; the read is written to that organisation's trail | **Target** — same, with tighter operator evidence | **Target** — same | **Current** | `BE app/core/authorization/audit_viewer.py:44-103`; `[04]` audit trail |
| Export audit evidence or feed a SIEM | **Conditional** — `AUDIT_EXPORT_ENABLED=false` and chart `auditExport.suspend=true` by default; export requires both enabled/unsuspended plus destination and GPG configuration, then scheduled encrypted export and cursor pull | **Conditional** — the same default-off controls; a failed delivery raises an alert and does not mean the file arrived | **Target** — same | **Target** — same | **Partial** | `BE flask_default_variables.yaml:593`; `BE charts/nv-backend/values.yaml:247-264`; `BE charts/nv-backend/templates/audit-export-cronjob.yaml:20`; `[04]` export and off-platform delivery |
| Key-custody map and subprocessor register | **No in-product map** — deployment document only | **No in-product map** — deployment document only | **Target** — documented custody for each data plane | **Target** — per-plane encryption with documented custody; customer-managed keys only with full in-scope coverage | **Target** | `[01]` levels; `[04]` evidence pack; `[05]` key-custody map |
| Read a deletion or close-out record | **No TRE record** — ordinary deletion | **Conditional** — eight per-plane disposition rows, residual-until dates, executor and close-out record | **Target** — same, with L2/L3 disposition decisions | **Target** — as Locked | **Current** | `BE app/core/closeout.py:369-443,860-940`; `[02]` close out; `[04]` close-out dispositions |
| Verify the audit chain | **Conditional** — chain status and capture-start date | **Conditional** — the same; tamper-evident, not tamper-proof; unsigned | **Target** — same | **Target** — same | **Current** | `[04]` honest properties; `[05]` tamper-evident |
| Treat `ORG_OVERSIGHT` as an audit reader | **No** — oversight is decision authority | **No** — not consulted by audit or governance viewers; grants project/tier/closeout approval and legal metadata | **Target** — remain separate | **Target** — remain separate | **Current** | `BE app/core/authorization/audit_viewer.py:62-91`; `BE app/core/authorization/governance_viewer.py:54-73`; `[04]` roles |

## 6. Project-state gate

Protected work passes through one tier-aware state gate:
`assert_protected_work_allowed`. The protected set is `start_app`,
`create_instance`, `write_file`, `upload_file`, `submit_import`,
`submit_export`, `submit_run`, `promote_output`, `copy_space` and
`clone_file`. `BE app/core/tre/gates.py:68-115,160-215`.

The transitions are `draft → submitted → active | refused | withdrawn`,
`active ↔ suspended`, `closing` through close-out, and `closed` as terminal.
`BE app/core/tre/project_policy.py:15-45`.

All rows below are **Current** at this pin.

| Project row | Ordinary protected actions (start, create, write, upload, import, run, copy, clone) | `promote_output` | `submit_export` | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **None** | Open: **Yes** (legacy L0 compatibility); Controlled: **No** | Open: **Yes**; Controlled: **No** | Open: **Yes**; Controlled: **No** | No project is never "unknown means open" for a controlled space. `gates.py:88-96`. |
| **`draft`** | Open: **Yes** (dormant L0 record); Controlled: **No** | Open: **Yes**; Controlled: **No** | Open: **Yes**; Controlled: **No** | The only tier-dependent named state. The open auto-created draft is a dormant governance record, not an activated project. `gates.py:96-100`; `FE src/modules/space/components/SpaceProjectPanel.vue:85-90`. |
| **`submitted`** | **No** | **No** | **No** | Approval is pending. |
| **`active`** | **Yes** | **Yes** | **Yes** | Normal working state. |
| **`suspended`** | **No** | **Yes** (output resolution only) | **No** | `gates.py:102-103`. |
| **`closing`** | **No** | **Yes** | **Yes** only with `allow_closing_release` | Wind-down export exception. `gates.py:104-110`. |
| **`closed`** | **No** | **No** | **No** | Terminal. |
| **`refused`** | **No** | **No** | **No** | Terminal. |
| **`withdrawn`** | **No** | **No** | **No** | Terminal. |
| **Unrecognised state value** | **No** | **No** | **No** | Fail closed. The None row covers a missing project; a null state follows the same tier rule. `gates.py:114-115`. |

Read the table with these exceptions and gaps:

- **Open draft is the tier-dependent named-state exception.** A controlled
  `draft` denies all protected work; an open `draft` allows it. The no-project
  row is the other tier-dependent legacy case. A blanket claim that `draft`
  denies all is wrong for Open.
- **Release is not in the protected set.** `release_request()` re-reads the
  controlled tier, request state and decision, owner approval,
  manifest/coverage/checks and release authority, but does not call
  `assert_protected_work_allowed`. A suspended or closed project is therefore
  not denied a release by this gate. `BE app/core/airlock/decide.py:530-700`;
  `[01]` currently says a closed project refuses all, which overstates this
  path.
- **Job submit does not call the project-state gate.** `submit_job` enforces
  pause, matrix, tier, pool, placement and capability, but not
  `assert_protected_work_allowed`. When jobs are enabled, a suspended or
  closed project can submit a job. This is a current protectedness gap, not a
  target-state claim. `BE app/core/runs/job_service.py:85,686-706`.
- **`submit_export` at `closing` is the only state-dependent exception** other
  than the Open draft rule. Release and reissue are separate authority acts.

## 7. Separation-of-duties invariants

The invariants below are enforced in backend source where marked **Current**.
Where a target delta exists, it is labelled **Target**. The rule is not
satisfied by a UI state or by a title.

| # | Invariant | Current enforcement | Target delta or required fix | Evidence |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Requester never decides their own request | **Current** — project submitter, tier requester, closeout requester, import requester and export requester are all refused as their own decider; airlock author, submitter and sponsor cannot decide; break-glass requester cannot second-approve | Same | `BE app/core/project_lifecycle.py:1276-1425,2070-2131`; `BE app/core/tier_requests.py:650-675`; `BE app/core/custody/imports.py:993-1023`; `BE app/core/airlock/decide.py:1020-1035` |
| 2 | Checker is assigned, eligible and human | **Current** — active assignment of the request's checker kind; live human tenant member; not m2m; sysadmin flag is not eligibility; self-assignment refused | Two distinct checkers at L2/L3, not two logins | `BE app/core/airlock/checkers.py:165-330`; commit `d1a8200` |
| 3 | Checker is not author, submitter, sponsor or run principal | **Current** — person-level separation on effective and real identity; run owner and sponsor resolved from the run principal | Same | `BE app/core/airlock/sod.py:181-216`; `BE app/core/authorization/separation.py:205-255` |
| 4 | Canonical checker decision does not release | **Current** — canonical decisions record only; legacy `decision=release` approves and releases in the same transaction only when the caller also holds release authority. A checker may later release only as an effective `RELEASE_AUTHORITY` holder with the owner's current approval; the deciding checker cannot also be the source approver. | Neither L2 nor L3 checker may release | `BE app/core/airlock/decide.py:1-16,530-700`; `BE app/controller/airlock_controller.py:3671-3735`; `[02]` L1 vs L2/L3 |
| 5 | Requester never releases | **Current** — real identity and effective identity both checked | Same | `BE app/core/airlock/decide.py:266-274` |
| 6 | Release needs a current data-owner approval bound to the request fingerprint | **Current** — exact-space `DATA_OWNER` only; custodian or pre-existing custodian approval rejected as needing re-approval; schema, fingerprint and long-stop checked | Same; L2/L3 owner or delegate is not a checker | `BE app/core/custody/owner_approval.py:225-240,326-390`; `BE app/core/airlock/decide.py:400-430` |
| 7 | Release authority is data-owner-backed | **Current** — the approving owner may release; otherwise an exact-space `RELEASE_AUTHORITY` whose nominator was a live human `DATA_OWNER`; no org-scope grant | Delegate may release only if not a checker | `BE app/core/airlock/access.py:165-235`; `BE app/core/airlock/decide.py:242-305` |
| 8 | Deciding checker cannot also be the source approver | **Current** — `decider_is_approver` blocks release; pre-impersonation marker checked | Same person-level dual control | `BE app/core/custody/owner_approval.py:95-155`; `BE app/core/airlock/decide.py:335-360` |
| 9 | Import custody: requester cannot decide; a machine cannot decide | **Current** — `DATA_OWNER` or `CUSTODIAN`, real and effective; no agent, m2m or system; requester refused | L2 data-owner approval for new datasets; L3 separate custodian and owner decisions | `BE app/core/custody/imports.py:993-1023`; `[02]` as a data custodian |
| 10 | Dataset version approval is data-owner-only | **Current** — exact-space `DATA_OWNER`; creator, requester and machine refused | Same, with version and conditions | `BE app/core/custody/dataset_versions.py:510-530` |
| 11 | Tier requester cannot decide; emergency approver is distinct | **Current** — requester refused at person level; emergency creator cannot be second approver; second approver identity must match; tenant route refuses emergency | Same; emergency approve still needs a route-level guard | `BE app/core/tier_requests.py:321-390,650-675,760-830`; `BE app/controller/space_controller.py:4192-4215` |
| 12 | Close-out requester, decider, executor and delete actor are distinct; execution is human-only | **Current** — requester ≠ decider; `CLOSEOUT_EXECUTOR` ≠ decider at person level; durable uid checked; delete actor ≠ decider; agent, m2m and system refused | Owner, data-owner and legal dispositions; same separation | `BE app/core/project_lifecycle.py:2070-2131,2290-2360`; `BE app/core/closeout.py:460-482,814-837,876-881` |
| 13 | Self-grant ban for TRE roles, capabilities and governance | **Current** — person-level target/actor match refused, including a second login or impersonation; target must be a live human tenant member; holder acceptance required | L3 second authorization for widening grants | `BE app/core/authorization/tre_roles.py:760-930,1380-1430`; `BE app/controller/space_controller.py:2495-2520` |
| 14 | Checker assigner cannot assign themselves | **Current** — person-level self-assignment refused, including impersonation | Two distinct people, not two logins | `BE app/core/airlock/checkers.py:300-330` |
| 15 | Operator access is break-glass, second-approved and not blind | **Current** — sysadmin request; second approver not requester; ticket, scope, expiry, target connection, tenant notice, append-only review; operator inherits target reach | L2 tightened; L3 scoped, time-limited and dual-authorised; still not operator-blind | `BE app/controller/break_glass_controller.py:106-330`; `[04]` operator access |
| 16 | Operator or sysadmin is not a checker by flag and does not get receipts | **Current** — eligibility excludes sysadmin; receipt scope excludes sysadmin; sysadmin may still assign checkers | Same, unless deployment policy explicitly changes it | `BE app/core/airlock/checkers.py:165-241`; `BE app/core/airlock/access.py:285-305` |
| 17 | Two independent checkers both approve | **Target** — not enforced; one decision per request in code | L2/L3; one approval releases nothing; disagreement returns, rejects or waits | `[02]` two checkers at L2/L3; `[05]` checker |
| 18 | Whole job-input approval with a distinct approver | **Target** — not enforced; `job_input` kind exists, generic job-kind submit default-off, no producer route wired | Approver not requester, sponsor or runner; byte change invalidates | `BE app/core/airlock/kinds.py:15-53`; `BE app/controller/airlock_controller.py:2259-2269`; `[02]` target model |
| 19 | L3 technical administration is separate from project management | **Target** — not enforced; L3 absent | Separation of technical administration from project management; widening grants need a second authorization | `[02]` roles; `[04]` duties |
| 20 | Legal and DPO authority does not approve platform actions | **Current** — `DPO` and `LEGAL_REVIEWER` grant metadata read and can record legal checkpoints; they do not decide project, import, export, tier or closeout | Same; legal-condition review only where deployment policy requires it, default off | `BE app/core/authorization/tre_roles.py:44-56`; `BE app/core/project_lifecycle.py:1205-1215`; `[04]` duties |

Separation edge cases worth stating plainly:

- A sysadmin is **not** an eligibility bypass for checkers. Assigning a
  sysadmin who is not a tenant member still fails `eligible_checker`.
- A space-admin row at Controlled is a checker assigner and a delete actor,
  but it is not the decider. `CLOSEOUT_EXECUTOR` is not a grant manager.
- Canonical checker decisions mint no link. The legacy `decision=release`
  alias approves and releases only when the caller also holds release
  authority. A checker may release only through an effective
  `RELEASE_AUTHORITY` and with the owner's current fingerprint approval; the
  deciding checker cannot also be the source approver.
- A custodian can decide an import but cannot source-approve an export or
  approve a dataset version.
- A machine principal is refused even if it holds a capability. Close-out
  execution and all airlock decisions and releases are human-only.

## 8. Grant and revoke authority

Every grant is exact-scope, identity-bound and recorded. Revocation must be
recorded at the same scope. TRE role, capability and governance grants are
pending until the holder accepts; an invitation is not a grant.

| Assignment | Grant authority | Revoke authority | Self-grant and separation limit | Evidence |
| :--- | :--- | :--- | :--- | :--- |
| **Legacy organisation role** | Organisation `MANAGER`; sysadmin where the route allows | The same | No self-escalation; TRE roles never satisfy this route | `BE app/controller/org_controller.py:754-768` |
| **Space or instance role at Open** | Explicit space-admin row, `MEMBERSHIP_ADMIN`, or organisation manager | The same | An invitation is not a grant; the named person must accept | `BE app/core/authorization/tre_roles.py:409-438` |
| **Space or instance role at Controlled** | `MEMBERSHIP_ADMIN` or organisation manager; invitation flow | The same; explicit role discovery on revoke | Explicit space-admin row excluded; identity-bound acceptance | `BE app/core/authorization/tre_roles.py:409-438`; `BE app/core/authorization/space_roles.py:234-260` |
| **TRE org role (`AUDITOR`, `GUARDIAN`)** | Organisation manager or sysadmin | Organisation manager or sysadmin | Person-level self-ban; target must be a live tenant member; holder accepts before the grant is effective | `BE app/core/authorization/tre_roles.py:905-1000` |
| **TRE space role (`DATA_OWNER`, `CUSTODIAN`, `PROJECT_OWNER`, `PROJECT_MANAGER`)** | Organisation manager or sysadmin | Organisation manager or sysadmin | Person-level self-ban; target must be live in the space; holder accepts before the grant is effective | `BE app/core/authorization/tre_roles.py:619-688,905-1000` |
| **Project role by nomination** | `PROJECT_OWNER` nominates a manager; `ORG_OVERSIGHT` or `PROJECT_OWNER` may nominate an owner with an oversight basis | Organisation manager or sysadmin through TRE-role revoke | The nominee accepts; the nomination alone creates no authority | `BE app/core/project_lifecycle.py:1731-1807` |
| **Governance duty (`DPO`, `LEGAL_REVIEWER`, `ORG_OVERSIGHT`)** | Organisation manager or sysadmin nominates | Organisation manager or sysadmin only; the holder cannot revoke an active assignment | Activation only by identity-bound acceptance of the named holder | `BE app/controller/org_controller.py:1009-1026`; `BE app/core/authorization/tre_roles.py:1320-1480` |
| **Airlock checker** | `MEMBERSHIP_ADMIN`, organisation manager, explicit space-admin row or sysadmin | The same | Assigner may not assign their own person; assignment does not create eligibility or release authority | `BE app/core/airlock/checkers.py:300-330,551-581` |
| **`RELEASE_AUTHORITY` capability** | Generic exact-space capability route; nominator must be a live human `DATA_OWNER` at the same space | Organisation manager or sysadmin; the holder may decline a pending grant; expiry | Holder accepts; self-grant refused; no organisation-scope grant is honoured | `BE app/controller/space_controller.py:2469-2520,2718-2753`; `BE app/core/airlock/access.py:165-235` |
| **`CLOSEOUT_EXECUTOR` capability** | Generic exact-space capability route by an organisation manager or exact-space `MEMBERSHIP_ADMIN` | Organisation manager or sysadmin; the holder may decline a pending grant; expiry | Holder accepts; self-grant refused; executor cannot be the closeout decider or manage grants | `BE app/core/authorization/capabilities.py:41-58`; `BE app/controller/space_controller.py:2718-2753`; `BE app/core/closeout.py:460-482` |
| **`MEMBERSHIP_ADMIN`, `WORKSPACE_LIFECYCLE`, `ROSTER_VIEW`, `RESOURCE_ADMIN`** | Space creation set, organisation-manager fan-out, migration or the organisation-manager predicate; not the generic space route | The same provenance or a direct retirement | No capability implies editor or data access | `BE app/core/authorization/capabilities.py:41-112` |
| **`LEGAL_METADATA_READ`, `ORG_OVERSIGHT`** | Governance-assignment acceptance only | Governance revocation or expiry | Metadata or oversight only; never data access or audit read | `BE app/core/authorization/tre_roles.py:44-56,1320-1480` |
| **Account manager** | No production writer route found; test helper only | Not implemented | Operational gap; do not present it as a user-facing grant flow | `BE app/core/authorization/account_manager.py:52-59`; `BE app/core/test_utils.py:121` |
| **Platform sysadmin** | Operator flag; no tenant-facing grant route | Operator process outside the product routes | Not checker eligibility; receipts exclude it; break-glass still requires a second approver | `BE app/core/authorization/tre_roles.py:519-560` |

Grant and revoke rules:

- **Person-level self-grant ban.** The check compares the real actor and the
  effective identity with the target person. A second login or an impersonated
  session does not evade it. `BE app/core/authorization/tre_roles.py:760-930`.
- **Target eligibility.** The target must be a live human tenant member for a
  TRE role, capability or governance assignment. A machine target is refused.
- **Holder acceptance.** New TRE role grants, capability grants, project
  nominations and governance assignments are pending until the named holder
  accepts. An unaccepted row never authorizes.
  `BE app/core/authorization/tre_roles.py:905-1000,1320-1480`;
  `BE app/core/authorization/capabilities.py:370-430`;
  `BE app/core/project_lifecycle.py:1731-1807`.
- **Expiry is enforced.** Grant start and end windows are recorded and
  reflected in effective access; the deployment profile records
  `grant_expiry=available`. `[01]` limits; `[02]` invite people.
- **Revocation is not transitive by default.** Revoking an organisation role
  does not remove space or instance roles that auto-assignment created
  earlier. At Controlled, explicit role discovery is performed and itemized
  decisions are required. `[02]` limits; `[04]` effective access.
- **No capability is an editor and no role is data access.** A capability
  grant must never be used as a substitute for an instance role or a dataset
  decision. `BE app/core/authorization/capabilities.py:25-68`.

## 9. Current gaps and the logically compliant end state

### 9.1 Current gaps

These gaps are code and record gaps, not only documentation wording. Each
states the current behaviour and the end state that would make the page's
target claims true.

| Gap | Current behaviour | Compliant end state |
| :--- | :--- | :--- |
| **L2/L3 tiers absent** | `SpaceTier` has two values; the database CHECK, matrix `TIERS` and frontend stop at open/controlled. The ladder cannot be selected or stored. `BE app/model/space.py:120-135`; `BE migrations/versions/nv2026110202_space_tier.py:48-53`; `BE app/core/capability_matrix.py:37`; `FE src/utils/spaceTier.js:1-60`. | Add the chosen internal names with a deliberate migration, matrix rows, readiness gate and frontend labels. Keep L2/L3 unavailable until evidence exists. |
| **Two-eyes checker absent** | One decision per request; no second-checker slot or requires-both state. `BE app/core/airlock/decide.py`. | L2/L3 requests carry two independent checker assignments; both must approve; one approval releases nothing; disagreement returns, rejects or waits; neither checker releases. |
| **Contained reviewer session absent** | Controlled checker work uses an ordinary project session behind the sidecar. `[02]` L1 vs L2/L3. | Checker-only contained session at L2/L3: paste-in blocked, no download or export of unreleased material, logged. Still not screenshot-proof. |
| **L2/L3 import airlock and new-dataset data-owner approval absent** | Import is an evidence-only custody decision over an existing live snapshot; `DATA_OWNER` or `CUSTODIAN` decides that current record, but there is no quarantine, checks, publication or mount. `[01]` import status; `[02]` as a data custodian. | L2 import airlock with data-owner approval for new datasets; L3 separate custodian and owner decisions; immutable versions; failed or missing required checks block approval. |
| **Whole job-input approval absent** | `job_input` kind exists, but generic job-kind submit is default-disabled and no producer route is wired. `BE app/core/airlock/kinds.py:15-53`; `BE app/controller/airlock_controller.py:2259-2269`. | A gated JOB IN request at L2/L3; approver not requester, sponsor or runner; a one-byte or image change invalidates the approval. |
| **Job submit bypasses the project-state gate** | `submit_job` enforces pause, matrix, tier, pool, placement and capability, but not `assert_protected_work_allowed`. A suspended or closed project can submit a job when jobs are enabled. `BE app/core/runs/job_service.py:85,686-706`. | Add the project-state gate at job submit, and at preflight if preflight is treated as authorization. No protected boundary should fail open. |
| **Space-admin residual at Controlled** | The row is not editor and not membership/lifecycle authority, but it still reads project/roster, assigns checkers, deletes a closed space and creates custody imports. `BE app/core/authorization/space_roles.py:187-210`; `BE app/core/authorization/project_authority.py:169-188,277-303`; `BE app/core/custody/common.py:482-523`. | Either remove the row from those predicates at Controlled and test the clean retirement, or document the bounded residual explicitly and test it. Do not call it history-only. |
| **Release is not project-state gated** | `release_request()` does not call `assert_protected_work_allowed`; a suspended or closed project is not denied by that gate. `BE app/core/airlock/decide.py:530-700`. | Decide the policy explicitly. If Closed means no release, add the gate; if wind-down release is allowed, document the exception and its conditions. |
| **Open close-out is not tier-gated** | The request, decision and execution services do not check the tier; an Open space with an active project can use the same close-out record. `BE app/core/project_lifecycle.py:1981-2147`; `BE app/core/closeout.py:860-940`. | Add a tier gate if close-out is meant to be TRE-only, or document the Open behaviour and test it. |
| **Non-sysadmin close-out executor cannot cancel open runs** | `stop_open_runs()` cancels only for a sysadmin; otherwise it returns failures, the workload check fails and the project stays `closing`. `BE app/core/closeout.py:341-366,860-940`. | Give the executor a governed run-stop path, or state that an operator/sysadmin must clear open runs before execution can complete. Do not claim the executor always stops runs. |
| **Uninspectable policy has no frontend** | Backend default-deny and owner-only PATCH exist, but the frontend has no control to set it. `BE app/model/tre_project.py:204-210`; `BE app/controller/space_controller.py:2916-2935`. | Add an owner/data-owner control in the project panel, or state that the policy is deployment/API-only. |
| **Controlled session start is attestation-gated** | `KASMVNC_POLICY_VERIFIED_SPIKES`, `KASMVNC_UNCOVERED_CHANNELS` and `SESSION_CHANNEL_CONTROLS_VERIFIED` all default empty; a controlled start requires all three policy spikes (`mount_precedence`, `cut_text_size`, `dlp_schema`), a covered or explicitly declared uncovered channel, and file-transfer/download/print attestations for the started channel. `BE app/core/spawner.py:2119-2128`; `BE app/core/spawners/kasmvnc_policy.py:78-80,150-187,461-560`; `BE flask_default_variables.yaml:93,105,113`. | State the deployment requirement. A user with correct editor rights is still refused without all three gates. This is a level capability gap, not a role gap. |
| **Account-manager writer missing** | Only a test helper writes `AccountManagerRole`. `BE app/core/authorization/account_manager.py:52-59`; `BE app/core/test_utils.py:121`. | Add a governed platform grant route, or document account-manager assignment as operated outside the product. |
| **Emergency approve has no route-level guard** | Create is sysadmin-only and requires an active project; the approve route has no sysadmin guard and only checks identity match to the named second approver. `BE app/controller/space_controller.py:4150-4174,4191-4215`; `BE app/core/tier_requests.py:413-419`. | Add the sysadmin/internal guard or an equivalent platform boundary and test it. |
| **`ORG_OVERSIGHT` is not an audit reader** | Audit and governance viewers do not consult it. This is intentional, but easy to misread. `BE app/core/authorization/audit_viewer.py:62-91`; `BE app/core/authorization/governance_viewer.py:54-73`. | Document oversight as decision authority for project, tier, closeout and legal metadata; audit and evidence remain with `AUDITOR`, `GUARDIAN`, managers and sysadmin. Do not merge the two. |
| **No organisation-scope release delegation** | `RELEASE_AUTHORITY` is exact-space and data-owner-backed only; an org-scope grant is not honoured. `BE app/core/airlock/access.py:200-235`. | Either narrow the user documentation so it never implies an org-scope release delegation, or implement an owner-backed org-scope delegation deliberately. |
| **Jobs are shipped but not a release capability** | Routes, tables, `COMPUTE_JOB` type and frontend exist; `COMPUTE_JOBS_ENABLED` defaults false and gates submit and mint only. Reads, cancel, receipts, logs and pool inventory remain live. `BE app/controller/jobs_controller.py:164-290,366-384`; `BE app/controller/api/jobs_v1.py:80-208`; `BE app/core/runs/job_service.py:834-840`; `BE flask_default_variables.yaml:745`; `FE src/modules/jobs`. | Do not present batch mode as an offered level capability. Keep submit and mint deployment-switched; do not describe reads as gated. |

### 9.2 The logically compliant end state

The rules below are the test of whether the model is coherent. They do not
assert that every rule is shipped.

- **One authority model.** Legacy organisation and space roles, six scoped TRE
  roles, eight exact-scope capabilities, checker assignments and governance
  duties. No role implies another; no capability implies editor or data
  access; no admin role is a checker or release authority.
- **Scope exactness.** Every assignment is platform, organisation, space,
  instance or resource pool. No organisation-scope release delegation; no
  space-scope role satisfies an organisation role; no TRE role satisfies a
  legacy manager or space-admin check.
- **Human decisions.** Agents, services and m2m principals never approve,
  check, promote, sign, release, decide custody or execute closeout.
  Human-only closeout execution and airlock decision and release survive any
  capability.
- **Independence.** Requester ≠ approver for project, import, export, tier and
  closeout; checker ≠ author, submitter, sponsor or run principal; assigner ≠
  checker; decider ≠ source approver; closeout decider ≠ executor ≠ delete
  actor; L2/L3 two distinct checkers both approve and neither releases.
- **Project gate completeness.** Every protected action, including job submit
  and any retained release path, consults the tier-aware state table.
  Controlled never fail-opens on a missing project; the Open draft and the
  no-project row are the tier-dependent legacy cases.
- **Level ladder.** Open and Controlled are the only offered levels. L2/L3 are
  target-state and every L2/L3 claim is labelled target. L2 is batch-only plus
  a contained reviewer session plus two checkers; L3 adds dedicated placement,
  tighter operator access, per-plane key custody and separation of technical
  administration from project management.
- **Deployment truth.** Job submit and mint are shipped code behind a
  default-off switch, not a release capability; reads, cancel, receipts, logs
  and pool inventory remain live. Controlled sessions require the three
  KasmVNC policy spikes, channel coverage and per-started-channel attestation.
  Legal review is
  policy-switched and off by default. Uninspectable release is default-deny
  and owner-only. Operator access is never blind.
- **Evidence honesty.** Audit is tamper-evident, not tamper-proof; roster is
  evidence, not proof of effective access; a recorded approval shows who
  decided, not legal authority; no complete-erasure claim while a residual
  copy or window remains.

### 9.3 What this page does not claim

- That Locked (L2) or Enhanced (L3) is available, selectable or stored.
- That researcher batch mode is an offered release capability.
- That import intake, quarantine, checks, dataset publication or read-only
  mounts are shipped.
- That two-checker dual control or contained reviewer sessions are shipped.
- That key custody, retention or session channel coverage is uniform across
  deployments.
- That an organisation-scope release delegation exists.
- That a checker decision, an administrative role or a platform title creates
  release authority.
- That job reads, cancel, receipts, logs or pool inventory are gated by
  `COMPUTE_JOBS_ENABLED`.
- That close-out is unavailable at Open; it is not tier-gated.
- That audit export is enabled by default.
- That delivery is universally identity-bound; external delivery is
  email/OTP-bound.
- That operator access is blind or that the audit trail is tamper-proof.

## 10. Source anchors

The page's evidence comes from the backend at pin `2cd1210` and the frontend
at pin `28095ac`. The main anchors are:

- **Tier and state:** `BE app/model/space.py:120-135`;
  `BE migrations/versions/nv2026110202_space_tier.py:48-53`;
  `BE app/core/capability_matrix.py:37`;
  `BE app/core/tre/gates.py:68-115,160-215`;
  `BE app/core/tre/project_policy.py:15-45`; `FE src/utils/spaceTier.js:1-60`.
- **Roles and capabilities:** `BE app/model/tre_role.py:28-41,64-70`;
  `BE app/core/authorization/tre_roles.py:44-56,409-560,905-1000,1130-1480`;
  `BE app/core/authorization/capabilities.py:25-68,267-430`;
  `BE app/core/authorization/space_roles.py:187-210,234-260`;
  `BE app/core/authorization/project_authority.py:88-150,169-345,472-519`.
- **Evidence reads:** `BE app/core/authorization/audit_viewer.py:62-91`;
  `BE app/core/authorization/governance_viewer.py:54-73`;
  `BE app/core/authorization/roster.py:110-170`.
- **Project and close-out:** `BE app/core/project_lifecycle.py:1205-1215,1981-2147,2235-2286,2322-2377`;
  `BE app/core/closeout.py:341-366,369-443,460-482,636-655,814-837,860-940`;
  `BE app/core/org.py:769-780`;
  `BE app/controller/space_controller.py:2846-3300,3891-3960,4150-4215`.
- **Airlock:** `BE app/core/airlock/access.py:33-120,165-305`;
  `BE app/core/airlock/decide.py:1-16,242-430,448-488,530-700`;
  `BE app/core/airlock/checkers.py:165-330,551-581`;
  `BE app/core/airlock/checks.py:1-10`;
  `BE app/core/airlock/sod.py:58-138,181-216`;
  `BE app/core/airlock/kinds.py:15-53`;
  `BE app/controller/airlock_controller.py:2259-2269,2780-2840,3671-3735`.
- **Audit export:** `BE flask_default_variables.yaml:593`;
  `BE charts/nv-backend/values.yaml:247-264`;
  `BE charts/nv-backend/templates/audit-export-cronjob.yaml:20`.
- **Custody:** `BE app/core/custody/imports.py:993-1023`;
  `BE app/core/custody/owner_approval.py:225-240,326-390`;
  `BE app/core/custody/dataset_versions.py:510-530`;
  `BE app/core/custody/common.py:482-523`.
- **Jobs:** `BE app/controller/jobs_controller.py:49-56,96-123,164-290,366-384`;
  `BE app/controller/api/jobs_v1.py:80-208`;
  `BE app/core/runs/job_service.py:85,414-500,686-706,828-945,834-840`;
  `BE app/model/job.py:17-288`; `BE app/model/resource_pool.py:34`;
  `BE flask_default_variables.yaml:745`; `FE src/modules/jobs`.
- **Sessions and attestation:** `BE app/core/spawners/kasmvnc_policy.py:42-55,78-80,150-187,461-560`;
  `BE app/core/spawner.py:2119-2128`;
  `BE flask_default_variables.yaml:93,105,113`.
- **Uninspectable policy:** `BE app/model/tre_project.py:204-210`;
  `BE migrations/versions/nv2026121152_project_uninspectable_release_policy.py:30`;
  `BE app/core/airlock/checker_content.py:406-465`;
  `BE app/controller/space_controller.py:2916-2935`.
- **Guides:** `[01]` release availability, levels, who does what;
  `[02]` permissions matrix, set up, checker, level change, close-out;
  `[04]` governance gates, roles and separation of duties, evidence, operator
  access; `[05]` agent, capability, checker, decision, effective access,
  release authority, run principal, space administrator.
