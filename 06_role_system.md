# The role and authority system

This page is the reference for who may act in a Nuvolos Trusted Research
Environment (TRE), at which scope, and with which authority. It describes how
the platform decides every request, the roles and grants it decides from, the
project-state gate every protected action passes through, and the
separation-of-duties rules that bind them.

The page stands alone. References such as `[01]` point to the sibling guides:
[01 Start here](01_start_here.md),
[02 For project teams](02_for_project_teams.md),
[03 For researchers](03_for_researchers.md),
[04 For compliance and legal](04_for_compliance_and_legal.md) and
[05 Glossary](05_glossary.md). The companion infrastructure page is
[07 Infrastructure](07_infrastructure.md).

## 1. How to read this page

This page describes the authority model as a whole: every protection level,
every role and every rule. It is the reference that acceptance tests and
implementation work are measured against.

Five words carry the model. Each means one thing only:

| Word | Meaning | Example |
| :--- | :--- | :--- |
| **Action** | One thing a person or principal can do, at one scope. Named `scope.object.verb`. | `instance.file.upload` |
| **Role** | A named set of actions at a scope, held by assignment. | Instance `EDITOR` |
| **Grant** | A named, exact-scope set of actions given to one person, who accepts it. | `RELEASE_AUTHORITY` |
| **Level policy** | What each protection level allows, per kind of subject (human, service, agent). | Agents may never hold an approve, promote, sign or decide action |
| **Decision** | A recorded human outcome — approve, return or reject — with a reason and a scope. | A checker's approval of an output request |

Matrix cells use these values:

- **Yes** — allowed at that level, within the stated scope and project state.
- **No** — refused at that level.
- **Conditional** — allowed only when the condition in the cell holds.
- **As Open** / **As Controlled** / **As Locked** — the same rule as the named
  lower level.
- **—** — the action does not apply at that level.

## 2. How a request is decided

Every request is decided by one authority kernel, in the same order:

```mermaid
flowchart LR
    R["Request"] --> A["Route names<br/>exactly one action"]
    A --> H{"Does the subject hold<br/>the action at this exact scope?"}
    H -- "no" --> X["Refused"]
    H -- "yes" --> L{"Level policy allows it<br/>for this subject kind?"}
    L -- "no" --> X
    L -- "yes" --> G{"Project-state gate<br/>allows it? (§7)"}
    G -- "no" --> X
    G -- "yes" --> S{"Separation-of-duties<br/>checks pass? (§8)"}
    S -- "no" --> X
    S -- "yes" --> OK["Allowed and recorded"]
```

1. **One action per route.** Every route names exactly one action. No route is
   decided by authentication alone, and no route is left without an action.
2. **Holders.** The kernel asks whether the subject holds that action at the
   exact scope. A subject holds an action through any of these sources:
   - a role (organisation, space, instance, resource pool or TRE role);
   - an accepted, live grant, including the data-use grant;
   - an accepted governance duty;
   - a checker assignment for the request kind;
   - a sponsor's delegation to an agent, within the agent's mission; an agent run also acts under its sponsor's data-use grants.

   An unknown action, a scope mismatch or a missing holder refuses the
   request.
3. **Level policy.** The space's level and the subject's kind (human, service
   or agent) are checked next. An agent can never hold an approve, promote,
   sign or decide action, whatever its role or grant says.
4. **Project state.** Protected actions then pass the project-state gate (§7).
5. **Separation of duties.** Finally, the decision service applies the
   person-level rules in §8, such as "a requester never decides their own
   request".

### The role–action catalogue

One catalogue defines every role and grant as a set of actions. It is the
single source of truth: the kernel decides from it, the roster explains
effective access from it, and the documentation is generated from it. Changes
to the catalogue are reviewed like code and carry a test that proves the route
behaves as declared.

Rules the catalogue keeps:

- **No hidden inheritance.** Only three ladders exist:
  - instance `EDITOR` includes `VIEWER`;
  - organisation `MANAGER` includes `FACULTY`, which includes `AFFILIATED`,
    which includes `MEMBER`;
  - `PROJECT_OWNER` includes `PROJECT_MANAGER`.

  No other role includes another. In particular, `DATA_OWNER` does not include
  `CUSTODIAN`.
- **Duties stay apart.** `CUSTODIAN` holds no export-approval action.
  `DATA_OWNER` holds no dataset-version, access or conditions action.
  `PROJECT_OWNER` and `PROJECT_MANAGER` hold no close-out execution action.
- **Grant names never appear inside a role**, and no action name contains
  "manage" or "admin".
- **Derived authority is explicit.** The three derivations the platform uses
  (a space admin is an editor at Open; a resource-pool manager covers
  descendant pools; automatic hand-out at Open, §5.4) are named resolvers in
  the catalogue, not extra rows.

## 3. Subjects and scopes

### Subjects

Authority is always attached to a subject, at an exact scope. Subject types
are not interchangeable.

| Subject | What it is | What it may do |
| :--- | :--- | :--- |
| **Person** | A live human connection in the tenant. | Hold roles, grants and governance duties; accept grants; make decisions. Every TRE role, grant and checker assignment names a live human tenant member, or a guest where Guests below allows it. |
| **Guest** | A recorded identity for a person outside the tenant, such as a hospital's controller representative, a data provider's custodian or an external checker. | Hold only the roles and duties listed under Guests below; accept them; make the decisions they carry. Never holds data access. |
| **Connection** | The authenticated session a person acts through. | Carry the person's authority. When a delegation or a platform operator impersonation is active, the platform records the **effective identity** and the **real actor** separately, and every separation check tests both. A **delegation** is a recorded, time-bounded grant by which one person acts for another within a stated scope. **Platform operator impersonation** of a person exists only through break-glass. It is read and repair only and carries no decision power. System flows that act for a person, such as scheduled jobs, run as recorded system principals. |
| **Principal** | A non-human workload identity: an agent, a run principal, a service or a machine-to-machine (`m2m`) client. | Act only within the scope and policy set by its sponsor or owner. A principal never approves, checks, promotes, signs, releases, decides custody or executes close-out. |
| **Sponsor** | The named human accountable for an agent. | Create, scope and revoke the agent. |

**Guests.** Some duty holders naturally sit outside the tenant: the
organisation that owns the data, an external custodian, an outside checker or
ethics reviewer. They take part as **guests**, not through borrowed tenant
accounts and not by proxy.

- An organisation manager invites a guest by name and states which role or
  duty the invitation is for. The guest signs in through federation with
  their own organisation's identity provider, or through an invited account
  with MFA. Acceptance is identity-bound, as for any holder.
- A guest may hold only these: the governance duties (`DPO`,
  `LEGAL_REVIEWER`, controller representative, information asset owner),
  `CUSTODIAN`, `AUDITOR`, airlock checker assignments, and the data steward
  role. A guest never holds an instance role, `BATCH_RESEARCHER`, a data-use
  grant, `DATA_OWNER`, `PROJECT_OWNER`, `PROJECT_MANAGER`, any grant in §5.4,
  `BREAK_GLASS_REVIEWER`, or an organisation `MANAGER` role.
- Guests hold review access and metadata access only, as their role or duty
  allows (§3 Access categories); never data access.
- Every record, receipt and roster shows a guest as a guest, with their home
  organisation. Separation rules treat a guest as a separate person like any
  other; the same person cannot also hold a tenant account in the same
  organisation.
- A guest's access ends when the role or duty ends, and in any case after 12
  months unless an organisation manager renews it; it is included in every
  access review.

### Scopes

Every role, grant and assignment is exact-scope. A role at one scope never
satisfies a check at another scope.

| Scope | What it contains | Authority boundary |
| :--- | :--- | :--- |
| **Platform** | The deployment and its platform operator surfaces. | The platform operator flag (stored as `is_sysadmin`) marks platform staff; it is not a tenant role. A platform operator runs the infrastructure and takes no tenant governance decision. Inside a tenant it performs only the closed list of acts in §5.1, each with a named route, a record in the tenant's trail and a tenant notice. The flag never makes a person checker-eligible, never grants a tenant governance role, grant or duty (except the onboarding and recovery acts and the platform-scope grants in §5.1 items 1 and 2), and never grants tenant data. |
| **Tenant** | The customer under contract, represented by its account resource pool and the pools beneath it. | The resource pool is the contract object. Pool mappings decide which organisations and spaces belong to a tenant. A **tenant member** is a person with an active role in an organisation or space mapped to the tenant's pools. Tenant-level actions belong to the manager of the root resource pool; there are no separate tenant roles. Audit and evidence reads follow pool mappings and never cross tenants. |
| **Organisation** | The administrative container for a customer. | Organisation roles administer the organisation. They do not approve dataset access and do not become space or instance roles. `AUDITOR` and `BREAK_GLASS_REVIEWER` are scoped to an organisation or a resource pool; `ORG_OVERSIGHT` is organisation-scoped. |
| **Space** | One project or one dataset space. A TRE project is one space; a dataset space is a curated data asset, not a working environment. | The space carries the protection level. Space-scoped TRE roles and grants resolve here. |
| **Instance** | A work area inside a space, holding files and applications. | Instance `EDITOR` and `VIEWER` control work in that instance. An instance is not a security boundary and never approves data or output. |
| **Resource pool** | The contract, resource and budget container. | Resource-pool `MANAGER` administers the pool's resources, budgets, node pools and job inventory. It gives no project data access. |

Data decisions have their own scopes: a dataset version, a request
fingerprint, a data plane, a recipient and a close-out disposition row. A role
at organisation or space scope never substitutes for a decision at data scope.

### Access categories

Three terms have one meaning each on this page and in the glossary.

- **Data access** is reading or working with project data in an instance or a
  job. Only the data-use grant gives it, together with an instance role or
  `BATCH_RESEARCHER`.
- **Review access** is recorded sight of the content under review, bound to one
  request. It is held by an assigned checker, a job-input checker or a custodian
  reviewing a quarantine. It is not data access and needs no data-use grant.
- **Metadata** is records that hold no data content: identifiers, roles,
  decisions, times, sizes and fingerprints. File names, prompts, responses and
  log text are content, except platform-assigned output names shown to a researcher while the output-name flag is on (§6.4). Decision notes (who, what, when, outcome and reason) are
metadata; their text is stored outside audit rows, with a reference and checksum in the row, and is scanned before it is saved. A note that quotes data is content and is redacted from metadata
views.

Model-gateway records and session logs are project data, so their content needs
a data-use grant. Auditors and owners without a grant see metadata only. Command
runs need a data-use grant. A command run is a one-off, non-interactive command a person submits to run in a project instance; its output and exit status are kept in a run record. Agent runs act under the sponsor's data-use grants
and stop when those lapse.

### The separation in one picture

```mermaid
flowchart TB
    P["Person or workload principal"] --> S["Exact scope"]
    S --> R["Role: set of actions"]
    S --> C["Grant: accepted set of actions"]
    S --> K["Checker assignment: review duty"]
    R --> A["Permitted action"]
    C --> A
    K --> D["Human disclosure decision"]
    D -->|"always a separate act"| L["Release by data owner<br/>or data-owner-backed authority"]
    L --> T["Delivery to named recipient"]
    W["Agent, run or service"] --> A
    W -.->|"never decides"| D
```

Three separations hold everywhere: no role or grant other than the data-use
grant gives data access, a checker decision does not release, and a workload
principal never decides. Review access is not data access (see Access
categories).

## 4. Protection levels

Each level adds controls to the one below it. Open is ordinary Nuvolos and is
not a TRE; it is listed to show the boundary. `[01]` gives the full level
table; the summary here is the role-relevant part.

| Level | Intended mode | Sessions and data paths | Outputs and imports | Agents, AI and network |
| :--- | :--- | :--- | :--- | :--- |
| **Open (L0)** | Ordinary Nuvolos, no TRE assurance. | Ordinary interactive sessions. A space administrator holds editor rights. | Ordinary downloads, links and exports. No TRE airlock. | Ordinary egress and agent use. |
| **Controlled (L1)** | Interactive research with governed import and export. | Applications delivered through the remote-desktop sidecar on channels with server-side controls. Multi-factor sign-in. Personal API keys are refused on TRE routes unless minted from an MFA sign-in, and live at most 12 hours; a federated sign-in with no MFA assertion is stepped up to platform MFA or refused. Explicit instance roles plus a data-use grant; a space-admin row grants nothing beyond Open. | Output airlock with a frozen manifest, one assigned checker, data-owner source approval and recipient-bound delivery. Import airlock with quarantine, checks and a custody decision. | Agents with their own identity and a named sponsor. Default-deny egress with a per-project list of approved destinations; the resolver resolves egress-ledger destinations only. No package installs or interactive environment builds over the network: environments are built in Open and enter as images (§6.4). Model calls go through the platform model gateway to approved providers. |
| **Locked (L2)** | Batch-only analysis of sensitive data. | No interactive researcher session. Researchers hold `BATCH_RESEARCHER` and work through jobs. Checkers review in a contained reviewer session. | Import airlock with new-dataset admission by the data owner, for a dataset new to the project. Two independent checkers who must both approve; neither releases. Whole job-input approval. | No direct internet and no outside model or API calls. An internal-only DNS resolver and a closed list of job-reachable platform APIs, none returning free text to the researcher. No runtime agents. Approved, pinned software only, including AI and ML batch jobs where the approved software permits. |
| **Enhanced (L3)** | Locked plus a dedicated deployment and tighter operations. | As Locked. | As Locked, with the custodian's import decision and the data owner's new-dataset admission, by two different people. | As Locked, on a dedicated deployment with per-plane documented custody, tighter platform operator access and technical administration separated from project management. |

### How levels are stored and changed

- A space stores its level as one of `open`, `controlled`, `locked` or
  `sealed`. The user-facing names are **Open (L0)**, **Controlled (L1)**,
  **Locked (L2)** and **Enhanced (L3)**.
- The level applies to every instance, workload and data path in the space.
- A level goes up with re-approval, or by an emergency level raise (§6.2). It
  never goes down in place: a move down
  needs a new space at the lower level and a governed migration of approved
  material only, through the release route in which a statistical check's exception applies (§6.3). [02] explains how a project's level is changed.
- Open, Controlled and Locked run on any cluster class whose evidence covers the level; Locked adds
  isolated storage. Enhanced is the only level that needs a **dedicated
  deployment**: a complete, separate Nuvolos installation with its own
  cluster, API, database and audit store. Raising a project to Enhanced moves
  it to a dedicated deployment through a governed migration; dataset spaces follow a separate migration procedure.
- A deployment offers a level once the cluster class that serves it has
  signed-off evidence for that level's controls. See
  [07 Infrastructure](07_infrastructure.md) §10.

## 5. Role and grant catalogue

A person may hold several roles, grants and duties. Each is evaluated on its
own, and the stricter rule applies to every sensitive action. The "Guide name"
column gives the name used in guides 01 to 05 where it differs.

### 5.1 Organisation, platform and workspace roles

| Role | Scope | Guide name | Granted by | Authority |
| :--- | :--- | :--- | :--- | :--- |
| **Platform operator** | Platform | Platform operator | Operator flag (`is_sysadmin`), set through the platform operator process | Employed by the hosting operator named in the deployment agreement, and runs the infrastructure. Takes no tenant governance decision. Inside a tenant, performs only the closed list below, each with a named route, a record in the tenant's trail and a tenant notice. Never checker-eligible; never a receipt reader. |
| **Organisation `MANAGER`** | Organisation | Organisation manager | Organisation-role grant; the first manager is set by the platform operator at onboarding, and a replacement by recovery (§9) | Organisation administration; TRE role and grant administration; project, level and close-out approval; audit and governance reads; checker assignment; declaring an incident; organisation job inventory. Never holds `ORG_OVERSIGHT` in the same organisation where any space is at Controlled or above (invariant 27). |
| **Organisation `FACULTY` / `AFFILIATED` / `MEMBER`** | Organisation | — | Organisation-role grant | Membership of the organisation. `MANAGER` or `FACULTY` may create a space. At Open, `FACULTY` receives `ROSTER_VIEW` on research spaces. No data access on its own. |
| **Space `SPACE_ADMIN`** | Space | Space administrator | Space-role grant | At Open: editor rights and the Open administration bundle. At Controlled and above: no authority. Membership, lifecycle, checker assignment, deletion and custody work belong to named grants and TRE roles. |
| **Instance `EDITOR`** | Instance | — | Instance-role grant or accepted invitation | Start applications; write, upload, copy and clone files; submit runs and jobs. At Controlled, it works together with a data-use grant. Not held by researchers at Locked and Enhanced. |
| **Instance `VIEWER`** | Instance | — | Instance-role grant or accepted invitation | Read access. Never a write or checker authority. |
| **`OBSERVER`** | Dataset space | — | Granted on a dataset space | Sees the dataset's root README and can request a viewer role. Nothing else: no file listing, download or table read. Exists only in dataset spaces. |
| **Resource-pool `MANAGER`** | Resource pool | Resource-pool manager | Platform operator grant at pool creation, pool invitation, or account-manager grant | Resource administration for the pool: budgets, limits, node pools, space mappings, reporting, users and job inventory. Holds no disclosure ceiling: the organisation's ceiling of model providers and egress destinations is set by `ORG_OVERSIGHT`, which is held apart from the organisation manager role wherever the organisation has a space at Controlled or above (invariant 27). The manager of the root pool holds the tenant's tenant-level actions. Managers of an ancestor pool inherit. No project data access. |
| **Account manager** | Platform | — | Platform operator grant through the governed platform grant route | Funds and administers the billing account or wallet: account and wallet surfaces, and resource-pool manager grants within the account. Sets no budgets or limits; the resource-pool manager does. |
| **Image manager** | Global, organisation or space | — | Global scope: platform operator grant. Organisation and space scope: appointed by the organisation manager at TRE levels. Scope-checked against the image catalogue | Image catalogue and image links within the covered scope; the security decision on software and image requests at Controlled and above. No data access. |

**Platform operator acts inside a tenant.** When the real actor holds the
platform operator flag, the kernel refuses every decide, approve, release,
grant, checker-assignment and receipt-read action, including while acting
through break-glass impersonation. Break-glass is read and repair only. The
closed list of platform operator acts inside a tenant is:

1. Onboarding bootstrap and manager recovery: create the organisation and its
   first organisation manager, or a new one when no live manager remains, under
   the recovery safeguards in §9.
2. Platform-scope grants: the account manager; a resource-pool manager when a
   pool is created; the image manager at global scope. At TRE levels the
   organisation manager appoints organisation- and space-scoped image managers.
3. Pause automated work.
4. Emergency level raise, under §6.2.
5. Disposition attestation at close-out, under §7.4.
6. Software and image decisions at Open only.
7. Use of the two-person emergency credential during an identity-provider
   outage.
8. Requesting break-glass and privileged-access grants, and countersigning another
   platform operator's request on the operations plane.
9. **Protective freeze**, when the platform detects a compromise: two platform
   operators freeze a project or a whole tenant. The freeze stops running
   work, revokes live delivery links and applies the preservation hold (§7.3).
   The tenant is notified at once. It lifts after 24 hours unless the tenant
   declares an incident, in which case the project stays suspended as an
   incident suspension. It carries no decision power and no data access.

Item 8 is an operations-plane act, not a tenant action, so the kernel refusal above
does not apply to it. A countersign never replaces a tenant approval: at Enhanced,
and at Locked where the tenant has opted in, the `BREAK_GLASS_REVIEWER` approves
break-glass before access, except under the Enhanced emergency exception (§6.5, invariant 26).

### 5.2 TRE roles and governance duties

| Role | Scope | Guide name | Granted by | What it decides or does | What it never does |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`AUDITOR`** | Organisation or resource pool | Auditor | Organisation manager; holder accepts | Read-only metadata within its scope: audit, governance, roster and request metadata, never content. | Edit, decide, gain data access or review the break-glass ledger. |
| **`BREAK_GLASS_REVIEWER`** | Organisation or resource pool | Customer-designated incident or security contact | Organisation manager; mandatory at Enhanced; holder accepts | As `AUDITOR`, plus review of the break-glass ledger, acknowledgements and contests. Receives break-glass notices; where none is nominated, notices go to organisation managers. Declares an incident, which suspends the affected project automatically. That is a protective act, not a decision about the project or its data, and the reviewer takes no other decision about projects or data. At Enhanced it approves platform operator access before it starts, except under the Enhanced emergency exception (§6.5), and signs an attestation of receipt on the evidence record as third signatory: it confirms the tenant received and reviewed the record, not that the controls were verified. Dedicated deployments can add independent assurance by an assessor the customer chooses, shown on the verdict page. At every level it can end a live platform operator grant. | Edit records, decide projects or data, or gain data access. Not the DPO. |
| **`DATA_OWNER`** | Space | Data owner | Organisation manager; holder accepts | Source approval for export, bound to the exact request fingerprint; new-dataset admission for a dataset new to the project, before its first mount and before any data-use grant there (§7.5); set the output-name anonymisation flag for the space (on by default at Locked and Enhanced); nominate `RELEASE_AUTHORITY` as a delegate; set the uninspectable-output policy and the disclosure thresholds (floor 10, raised but never lowered); give the approval for a statistical exception on a request held in `in_review` (§8); add extra output checks; approve model providers and egress destinations with the project owner and a third person (§6.3); request a level raise; read the project record (metadata only). | Decide dataset access, set dataset conditions or approve dataset versions; approve their own request; source-approve an export they requested. |
| **`CUSTODIAN`** | Space | Data custodian | Organisation manager; holder accepts; an organisation manager holds it only through the small-team route (§7.8) | Import decision, after viewing the check results, checksums and quarantined files (§6.3); approval of each dataset version, which publishes it in the dataset space as one event; add dataset-specific import checks; custody record keeping; signing each close-out disposition row and the key disposition with the platform operator, before approval; request a level raise. | Source-approve an export; decide an import or approve a version they requested or created. |
| **`DATA_STEWARD`** | Dataset space | Data steward | Organisation manager; holder accepts | Submits import requests into the dataset space, including the first import of a dataset; the custodian then decides each import (§6.3). | Decide an import, approve a version, admit a dataset or source-approve an export; never the custodian who decides the import it submitted. |
| **`PROJECT_OWNER`** | Space | Project owner | Grant or nomination; holder accepts | Everything `PROJECT_MANAGER` does, and is accountable for access reviews; approve project, level and close-out as an independent project approver (§8); approve a person for a data-use grant (a sole owner who is also a researcher does so only through the small-team route, §7.8); switch on pay-as-you-go for a space; nominate a `PROJECT_MANAGER`; propose the uninspectable-output policy; approve model providers and egress destinations with the data owner, and with a third person for the conditions leg (§6.3). An owner nomination carries a recorded oversight basis. | Approve their own request, access or export; execute close-out. |
| **`PROJECT_MANAGER`** | Space | Project manager | Grant or nomination; holder accepts | Write, submit and suspend the project; perform access reviews; resume it once an independent project approver has recorded a resume decision and the resume precondition for the trigger holds (§7.3); request close-out; read the project record (metadata only) and, with `ROSTER_VIEW`, its roster. | Approve, invite or change roles on its own authority; widen its own scope; execute close-out. |
| **`BATCH_RESEARCHER`** | Space, at Locked and Enhanced | Researcher at Locked or Enhanced | `MEMBERSHIP_ADMIN` or organisation manager, through invitation; holder accepts; works together with a data-use grant | Submit, read, list and cancel jobs; submit code in a `job_input` request, the only route for code; submit import and output requests; promote exact outputs by the name shown (platform-assigned while the output-name flag is on) into project files, still without reading them; read run records, including the job's disclosure report, and platform status lines; see the names and sizes of files in a job's output area, to choose what to stage. | Read or write project files; start a session; see file content before release. |
| **Governance `DPO` / `LEGAL_REVIEWER`** | Organisation, or an exact space for project duties | DPO; legal reviewer | Nominated by an organisation manager; identity-bound acceptance; time-bounded | Acceptance activates `LEGAL_METADATA_READ` at the scope. A space-scoped legal reviewer records the project legal checkpoint and the close-out legal disposition where organisation or project policy requires them. | Access data; approve a project, import, export, level change or close-out; stand in for a legal decision process. |
| **Governance `ORG_OVERSIGHT`** | Organisation | Organisational oversight | Nomination plus identity-bound acceptance | Activates `ORG_OVERSIGHT`: project, level and close-out approval within the organisation; legal metadata read at the owning organisation. Held apart from the organisation manager role wherever the organisation has a space at Controlled or above (invariant 27). | Read audit or governance evidence; edit records; decide outside its organisation; hold an organisation `MANAGER` role in the same organisation where any space is at Controlled or above. |
| **Governance controller representative** | Organisation or dataset space | Controller representative | Nominated by an organisation manager; identity-bound acceptance | Agrees a project's access to a dataset. The agreement is a recorded decision bound to the dataset, the project and the purpose. Where the information asset owner's conditions do not already permit a model provider or destination, the controller representative's recorded authorisation is the third leg (§6.3). | Set conditions; approve versions; access data on the strength of the duty. |
| **Governance information asset owner** | Dataset space | Information asset owner | Nominated by an organisation manager; identity-bound acceptance | Sets, changes and revokes the conditions that apply to a dataset and its versions. Conditions exist before the first mount; "no conditions" is a recorded choice. A change or revocation notifies the data owner and suspends dependent data-use grants until the controller representative agrees again, and freezes the affected instances until the custodian has reviewed them. Conditions may permit a model provider or destination (§6.3). | Agree access; approve versions; access data on the strength of the duty. |

### 5.3 Checker assignment and workload principals

| Subject | Scope | How created | Authority | Limits |
| :--- | :--- | :--- | :--- | :--- |
| **Airlock checker** | Space assignment for one request kind | Assigned by a `MEMBERSHIP_ADMIN` or organisation manager; a holder of `EDITOR` or `BATCH_RESEARCHER` in the space assigns checkers only through the small-team route (§7.8) | Claim, review, reassign and decide requests of the assigned kind. | Must be a live human tenant member with an active space or organisation role. Cannot be the requester, author, submitter, sponsor, run principal or a machine. An assigner never assigns themselves. At Locked and above, each output request has two distinct checkers. |
| **Agent principal and sponsor** | Agent, with a named human sponsor | Created by the sponsor | Submit runs, jobs, output requests and import requests where policy allows. The sponsor is accountable for the agent. Agent runs act under the sponsor's data-use grants and stop when those lapse. | An agent never approves, checks, promotes, signs, releases or acts as custodian. A sponsor never checks its agent's output. Agents run at Open and Controlled only. Agent keys at Controlled live at most 12 hours, minted from the sponsor's MFA sign-in. When an agent makes a request, its sponsor counts as the requester. |
| **Run principal, service, `m2m`** | Workload or machine | Workload identity issued by the platform | Decides nothing. | Refused at every airlock, custody, close-out and role decision surface. A run principal is a protected identity in checker separation. |

### 5.4 Grants

A grant is a named, exact-scope set of actions given to one person. Grants
never give data access, except the data-use grant, which exists for exactly
that purpose. Review access comes from a checker assignment or a custodian's
quarantine duty, bound to one request; it is not a grant.

| Grant | Scope | Guide name | How granted | What it buys |
| :--- | :--- | :--- | :--- | :--- |
| **`MEMBERSHIP_ADMIN`** | Exact space | Membership administrator | Open: space creation set and automatic hand-out to organisation managers. Controlled and above: named grant, accepted | Membership, invitations and role changes; checker assignment. |
| **`WORKSPACE_LIFECYCLE`** | Exact space | Workspace administrator | Open: space creation set and automatic hand-out to organisation managers. Controlled and above: named grant, accepted | Empty-instance creation and lifecycle. |
| **`ROSTER_VIEW`** | Exact space | — | Open: space creation set and automatic hand-out to `FACULTY`. Controlled and above: named grant, accepted | Redacted roster and effective-access read, including organisation roles that grant access. |
| **`RELEASE_AUTHORITY`** | Exact space | Release delegate | Nominated by a live human `DATA_OWNER` of the same space; holder accepts | Performs the release act for checker-approved output, only with a current source approval by the data owner that matches the request fingerprint. |
| **`CLOSEOUT_EXECUTOR`** | Exact space | — | Granted by an organisation manager or exact-space `MEMBERSHIP_ADMIN`; holder accepts | Human-only close-out execution: revoke access, stop sessions and runs in the space, record the checks, delete the closed space. Never the close-out decider; never a grant manager. The grant lasts until deletion and is the last revocation (§7.4). |
| **`LEGAL_METADATA_READ`** | Exact organisation or space | — | Acceptance of a `DPO` or `LEGAL_REVIEWER` duty | Agreement and request metadata. Recording a legal checkpoint needs the exact-space grant. Never bytes or audit rows. |
| **`ORG_OVERSIGHT`** | Exact organisation | — | Acceptance of an `ORG_OVERSIGHT` duty | Organisation oversight; project, level and close-out approval; sets the organisation's ceiling of model providers and egress destinations; legal metadata at the owning organisation. Held apart from the organisation manager role wherever the organisation has a space at Controlled or above (invariant 27). Never an audit reader. |
| **Data-use grant** | Person, project and dataset | — | Issued by the platform in an `active` project once the controller representative has agreed the project's access, the project owner has approved the person and every training or eligibility condition is met (or, through the small-team route, the sole owner approves their own grant, §7.8) | Data access to that dataset within the project, through the person's instance role or `BATCH_RESEARCHER` role. At Locked and Enhanced the data-use grant lets the person's approved jobs read the dataset; the person never reads content before release. Lapses as soon as any of its conditions lapses. |

Resource administration is the resource-pool `MANAGER` role (§5.1). There is
no separate resource-administration grant. At Enhanced, the guides'
"technical administrator" is a person holding `WORKSPACE_LIFECYCLE` or
resource-pool `MANAGER` for the project.

Rules that apply to every grant:

- **Automatic hand-out at Open only.** At Open, the creator of a research
  space receives the **space creation set** (`MEMBERSHIP_ADMIN`,
  `WORKSPACE_LIFECYCLE` and `ROSTER_VIEW` for that space), and some grants
  are handed out automatically by role, as listed above. At Controlled and above, every grant
  goes to a named person and is **pending** until that person accepts. An
  unaccepted grant never authorises.
- No grant other than the data-use grant gives data access, and no grant
  makes its holder an instance editor. Review access is never a grant.
- `RELEASE_AUTHORITY` is valid only when its nominator was a live human
  `DATA_OWNER` of the same space. It exists at space scope only; release
  authority is never delegated at organisation scope.
- Self-grant is refused at person level, including through a second login or
  an impersonated session. The target is always a live human tenant member.
- A grant past its end date stops authorising at that moment, and an expiry
  sweep marks it expired.

## 6. What each level allows

Each matrix reads across the four levels. These matrices are the level policy
applied to the role and grant catalogue.

### 6.1 Membership and access administration

| Action | Open (L0) | Controlled (L1) | Locked (L2) | Enhanced (L3) |
| :--- | :--- | :--- | :--- | :--- |
| Read instance content | **Yes** — viewer or editor; a space admin is an editor | **Yes** — explicit viewer or editor role plus a data-use grant | **Conditional** — no researcher reads files; `BATCH_RESEARCHER` sees run records, status lines, output names (platform-assigned while the output-name flag is on) and sizes; checkers have review access inside the contained reviewer session | **As Locked** |
| Create an empty instance | **Yes** — space admin, `WORKSPACE_LIFECYCLE` or organisation manager | **Conditional** — `WORKSPACE_LIFECYCLE` or organisation manager; allowed before activation (§7.2) | **As Controlled** | **Conditional** — `WORKSPACE_LIFECYCLE` held by someone who is not the project owner or manager |
| Invite a person and record acceptance | **Yes** — space admin, `MEMBERSHIP_ADMIN` or organisation manager | **Conditional** — `MEMBERSHIP_ADMIN` or organisation manager; identity-bound acceptance; allowed before activation, pending until the project is `active` (§7.2) | **As Controlled** | **Conditional** — as Controlled; a grant that widens access needs a second authorisation |
| Change or revoke a space or instance role | **Yes** — space admin, `MEMBERSHIP_ADMIN` or organisation manager | **Conditional** — `MEMBERSHIP_ADMIN` or organisation manager, through the same governed path for granting and revoking; revocation lists every derived role and grant for itemised decision | **As Controlled** | **Conditional** — as Controlled; widening needs a second authorisation |
| View roster and effective access | **Yes** — space admin, `ROSTER_VIEW`, organisation manager, `AUDITOR` or `BREAK_GLASS_REVIEWER` | **Conditional** — `ROSTER_VIEW`, organisation manager, `AUDITOR`, `BREAK_GLASS_REVIEWER` or a live space TRE role | **As Controlled** | **As Controlled** |
| Assign checkers | **Yes** — `MEMBERSHIP_ADMIN` or organisation manager; never self | **Conditional** — the same assigners, and no holder of `EDITOR` or `BATCH_RESEARCHER` in the space outside the small-team route (§7.8); one eligible checker per request kind; allowed before activation (§7.2) | **Conditional** — the same assigners, with the same limit; two distinct eligible checkers per output request | **As Locked** |
| Resource-pool administration | **Yes** — resource-pool `MANAGER` | **Yes** — resource-pool `MANAGER` | **Yes** — resource-pool `MANAGER` | **Conditional** — resource-pool `MANAGER` who is not the project owner or manager |
| Image catalogue administration | **Conditional** — image manager within scope | **Conditional** — image manager within scope; the image digest of every session and job is recorded | **Conditional** — as Controlled; only approved, pinned images run | **As Locked** |
| Account and wallet management | **Conditional** — account manager | **Conditional** — account manager | **Conditional** — account manager | **Conditional** — account manager |

### 6.2 Project lifecycle and governance

| Action | Open (L0) | Controlled (L1) | Locked (L2) | Enhanced (L3) |
| :--- | :--- | :--- | :--- | :--- |
| Create a project space and bootstrap its project record | **Yes** — space creation: organisation `MANAGER` or `FACULTY`; bootstrap: `PROJECT_OWNER`, `ORG_OVERSIGHT` or organisation manager | **Yes** — the same split; creating the space grants no project-data access | **Yes** — as Controlled, on a cluster class whose evidence covers Locked | **Yes** — as Locked, on a dedicated deployment |
| Map a space to an account or wallet | **Conditional** — two recorded decisions: a project-side resource decision and a pool-side funding decision; outside the seven governance gates; allowed before activation (§7.2) | As Open | As Open | As Open |
| Edit purpose and terms; submit the project | **Yes** — `PROJECT_OWNER`, `PROJECT_MANAGER` or organisation manager | **Yes** — the same writers; edits before submission, submission only from `draft` | **As Controlled** | **As Controlled** |
| Approve or reject project activation | **Yes** — an independent project approver (§8) | **Yes** — the same independent project approver; purpose, owner, agreement, dataset and readiness decisions recorded | **As Controlled**, plus the data owner's new-dataset admission of each dataset new to the project (§7.5) | **As Locked** |
| Suspend or resume a project | **Yes** — project writer or organisation manager, or automatically on any trigger in §7.3; suspend from `active`; resume from `suspended` with a recorded decision by an independent project approver (§8), once the precondition for the trigger holds (§7.3) | **As Open** | **As Open** | **As Open** |
| Nominate and accept a project owner or manager | **Yes** — `PROJECT_OWNER` or `ORG_OVERSIGHT` nominates; the named holder accepts; an owner nomination carries an oversight basis | **As Open** | **As Open** | **Conditional** — as Open; the nominee holds no technical administration in the same project |
| Record a project's data agreement version and its signatories | **Yes** — a project writer or organisation manager records it; append-only version record | **Yes** — as Open; a change on a submitted or active project reopens review | **As Controlled** | **As Controlled** |
| Request a level raise | **Yes** — project owner, project manager, data owner, custodian or organisation manager; project `submitted` or `active` | **Yes** — the same requesters; raise to Locked | **Yes** — the same requesters; raise to Enhanced | **No** — top level |
| Decide a level raise | **Conditional** — an independent project approver (§8), never the requester; project `active`; re-attestation and a security decision first; each standing export arrangement is re-approved under the new level or ends (§7.6) | **As Open** | **Conditional** — as Open, plus a governed migration to a dedicated deployment | — |
| Emergency level raise | **Conditional** — a platform operator creates it, from Open to Controlled, on the same cluster class, for a space with a project record that is not `draft`, and refused on a `draft` project; a distinct, named second approver confirms it on the same guarded route; the tenant is notified. It lasts 72 hours. If no ordinary level decision confirms it by then, the level holds and the project suspends. The confirming ordinary level decision can be taken while the project is `suspended`. | **Conditional** — as Open, from Controlled to Locked | **No** — never raised from Locked; Enhanced is never an emergency target | **No** — top level |
| Record a legal checkpoint or DPO advice | **Yes** — exact-space `LEGAL_METADATA_READ`, where organisation or project policy asks for it | **As Open** | **Yes** — as Open; a legal checkpoint recorded where policy requires one | **As Locked** |
| Request close-out | **Yes** — a project writer, from `active` or `suspended`, also under an expired or terminated agreement; records one disposition per close-out plane and a key disposition, which the custodian and the platform operator sign before approval. Requesting close-out is not a protected action, so a suspended project can request it; it is refused while any output request is pending, so every output request is submitted first | **As Open** | **Yes** — as Open; owner and data-owner dispositions recorded, and a close-out legal disposition where policy requires one | **As Locked** |
| Approve close-out | **Yes** — an independent project approver (§8), not the requester; all eight plane rows and the key disposition present and signed; the wind-down condition recorded; a close-out legal disposition where policy requires one | **As Open** | **As Open** | **Conditional** — as Open, plus a second authorisation by another independent project approver |
| Execute close-out | **Yes** — human `CLOSEOUT_EXECUTOR`, not the decider; revokes space roles, data-bearing grants and scoped agent keys, leaving its own grant to be revoked last at deletion; stops sessions and runs; never cleans up a shared-mode home folder; reports organisation-scoped residual access; records each check. The custodian and the platform operator sign each plane's disposition row and the key disposition before approval (§7.4) | **As Open** | **As Open** | **As Open** |
| Delete a closed space | **Conditional** — `CLOSEOUT_EXECUTOR`, not the decider; project `closed` and close-out executed. A space with no project record is deleted as ordinary Nuvolos | **Conditional** — `CLOSEOUT_EXECUTOR`, not the decider; project `closed` and close-out executed | **As Controlled** | **As Controlled** |
| Switch on pay-as-you-go for a space | **Conditional** — the project owner decides | As Open | As Open | As Open |
| Declare an incident | **Yes** — an organisation manager or the `BREAK_GLASS_REVIEWER`; a declared incident suspends the project (§7.3); declared during a protective freeze, it keeps the project suspended as an incident suspension (§5.1 item 9) | As Open | As Open | As Open |
| Give the second authorisation | — | — | — | **Conditional** — an independent project approver other than the first decider, wherever Enhanced requires a second authorisation |

### 6.3 Data ingress, egress and copies

| Action | Open (L0) | Controlled (L1) | Locked (L2) | Enhanced (L3) |
| :--- | :--- | :--- | :--- | :--- |
| Upload a working file into an instance | **Yes** — instance `EDITOR` | **Yes** — instance `EDITOR`, through the working-file upload lane only: required automated checks (malware scan, file-type allow-list, and a direct-identifier scan for tabular files; anything else is refused and goes through the import airlock), recorded in the audit trail, under the space's policy: `block` turns the lane off, `limit` (default) applies the 100 MiB per-file cap, and `allow` applies the deployment's maximum file size; under either, tabular files are capped at 10 MiB each. Uploaded files are project files, and reading them needs an instance role and a data-use grant. A tabular upload declares its purpose. Keeping direct identifiers out of a tabular file is a user obligation, which the direct-identifier scan backs by detection. Data that is a dataset enters through the import airlock. | **No** — data enters through the import airlock | **As Locked** |
| Submit an import request | **No** — ordinary platform routes | **Yes** — a project member or agent, in an `active` project, and a dataset space's `DATA_STEWARD` for its import; the source lands in a per-request quarantine | **Yes** — a project member, including `BATCH_RESEARCHER` | **As Locked** |
| Run import checks | **No** | **Yes** — the configured checks run on the quarantined bytes; a failed or missing required check blocks approval | **As Controlled** | **As Controlled** |
| Decide an import | **No** | **Conditional** — `CUSTODIAN` who is not the requester or the data steward who submitted the import; never a machine | **Conditional** — as Controlled; the data owner's new-dataset admission for a dataset new to the project is a separate act, needed before its first mount | **Conditional** — the `CUSTODIAN`'s import decision and the `DATA_OWNER`'s new-dataset admission, by two different people |
| View quarantined files | **No** — no import airlock | **Yes** — `CUSTODIAN` reviewing an import sees the check results and checksums and opens the files read-only in the quarantine viewer | **Conditional** — `CUSTODIAN` reviewing an import sees the check results and checksums and opens the files only inside a contained review session, as checkers do | **As Locked** |
| Publish and mount imported data | **No** | **Yes** — the custodian's approval publishes an immutable dataset version; a project mounts it read-only in an `active` project, once the controller representative has agreed its access | **Conditional** — the custodian's approval publishes the version in the dataset space as one event; for a dataset new to the project, the data owner's new-dataset admission is given per project before its first mount and before any data-use grant there; conditions exist before the first mount | **As Locked** |
| Approve a dataset version | **No** | **Conditional** — `CUSTODIAN`; never the creator, the requester or a machine | **As Controlled** | **As Locked** |
| Set dataset conditions | **No** | **Conditional** — the dataset's information asset owner; conditions exist before the first mount, and "no conditions" is a recorded choice | **As Controlled** | **As Locked** |
| Agree a project's access to a dataset | **No** — ordinary dataset sharing | **Conditional** — the dataset's controller representative; a recorded decision bound to dataset, project and purpose | **As Controlled** | **As Controlled** |
| Issue a data-use grant to a person | **No** — ordinary sharing | **Conditional** — per person, project and dataset; requires the controller representative's agreement, the project owner's approval of the person and every training or eligibility condition (or, through the small-team route, the sole owner's approval of their own grant, §7.8) | **As Controlled** | **As Controlled** |
| Approve a model provider or egress destination | **No** — ordinary egress | **Conditional** — each ledger entry needs three people: the project's `DATA_OWNER` and `PROJECT_OWNER`, who are two different people, and a third person who holds the information asset owner's conditions that permit it or gives the controller representative's recorded authorisation. The ceiling is set by `ORG_OVERSIGHT`, which is held apart from the organisation manager role wherever the organisation has a space at Controlled or above (invariant 27). External model providers are off by default for any project whose recorded attribute "holds personal data" is yes, which is the default until the controller representative sets it at set-up | **No** — no outside egress | **As Locked** |
| Submit an output request | **No** — ordinary downloads and links | **Conditional** — a project member or an agent stages exact files; the platform freezes a manifest with checksums, runs the checks and produces a staging coverage report; submission releases nothing; an unselected staged file never blocks and is never released | **Conditional** — `BATCH_RESEARCHER` stages selected files from a job's output area by the name shown (platform-assigned while the output-name flag is on) | **As Locked** |
| Source-approve an export | **No** | **Conditional** — exact-space `DATA_OWNER`; approval bound to the exact request fingerprint | **As Controlled** | **As Controlled** |
| Record the checker decision | **No** | **Conditional** — one assigned, eligible, independent checker, holding review access to read-only inline content | **Conditional** — two assigned, eligible, independent checkers; both approve; one approval releases nothing; a disagreement returns or rejects | **As Locked** |
| Release and deliver approved output | **No** | **Conditional** — the approving data owner or a data-owner-backed `RELEASE_AUTHORITY`; current source approval bound to the request fingerprint; no held check (a malware, secret, integrity or file-type failure, or a required check that did not run); a failed statistical check releases only once the request has left `in_review` with the checker's rationale and the data owner's approval recorded (§8); no coverage gap; never the requester; a checker who releases is never also the source approver; single-use recipient-bound delivery link; an external recipient's one-time code, sent by email at Controlled or by text message to a recorded phone number at Locked and above, is checked before the link is claimed, and the phone number is part of the request fingerprint | **Conditional** — as Controlled; neither checker releases | **As Locked** |
| Set the uninspectable-output policy | **No** | **Conditional** — the `DATA_OWNER` of the space sets it; `PROJECT_OWNER` may propose it; default deny; set before training starts | **Conditional** — as Controlled; uninspectable output is reviewed in the contained session | **As Locked** |
| Set output-name anonymisation for a space | **No** | **Conditional** — the space's `DATA_OWNER` sets it, per space | **Conditional** — the space's `DATA_OWNER` sets it; on by default | **As Locked** |
| Copy or transfer across a space boundary | **Yes** — ordinary platform copy | **Conditional** — only through a two-decision route: export from the source space and import into the destination space. The recipient is the destination space's import quarantine, never a person's device; a move of a project to a dedicated deployment uses the same route, and dataset spaces use a separate migration procedure. A snapshot of another space at Controlled or above is imported only after that space has released it through its output airlock | **As Controlled** | **As Locked** |
| Clone or snapshot within the project | **Yes** | **Yes** — passes the project-state gate | **Yes** — as Controlled | **As Locked** |
| Approve a whole job input | **No** | **No** — the requester selects inputs from current state or a snapshot; the platform snapshots the selection | **Conditional** — one assigned `job_input` checker, who is not the requester, sponsor or runner, approves a byte-for-byte copy of the input and the image; any change invalidates the approval. Code reaches a job only through this request. | **As Locked** |
| Approve a job secret | **Conditional** — an assigned `secret` checker, never the secret's creator or last editor, and never the job runner | **Conditional** — as Open: an assigned `secret` checker approves the secret before submit, and the approval is live and bound; the secret's destination must be in the egress ledger | **Conditional** — the approval runs through the `secret_request` airlock, and the destination must be an internal platform service | **As Locked** |
| Configure required checks | **No** | **Yes** — the Nuvolos baseline for each level, which nobody can weaken (bypass limits in §6.5); the data owner sets disclosure thresholds, with a floor of 10 that can be raised and never lowered, and adds output checks; the custodian adds dataset-specific import checks; every change is a recorded configuration change | **As Controlled** | **As Controlled** |

### 6.4 Sessions, compute and agents

| Action | Open (L0) | Controlled (L1) | Locked (L2) | Enhanced (L3) |
| :--- | :--- | :--- | :--- | :--- |
| Start an interactive application | **Yes** — instance `EDITOR` | **Conditional** — instance `EDITOR` plus a data-use grant, project `active`, multi-factor sign-in, on a channel whose controls are verified for the cluster class | **No** — batch only | **As Locked** |
| Session clipboard and transfer | **Yes** — ordinary session | **Conditional** — copy-out always blocked; paste follows space policy, with a default of `limit` at 1 KiB per paste (a space may set `block`; `allow` still respects the deployment cap); file transfer, download and print blocked server-side; every transfer attempt recorded by direction, size and outcome | **No** — no researcher session | **As Locked** |
| Contained reviewer session | **No** | **No** — checkers review through the read-only inline view, which is rendered behind the sidecar with the same controls | **Yes** — checkers only, with review access; paste-in blocked; no download or export of unreleased material; every session recorded as audit entries (start, stop, files opened), with no screen recording | **As Locked** |
| Submit a human command run | **Yes** — instance `EDITOR` | **Conditional** — instance `EDITOR` and a data-use grant, project `active` | **No** — batch jobs only | **As Locked** |
| Submit a human batch job | **Yes** — instance `EDITOR`; pause, matrix, level, project-state, pool, placement and cap submit checks | **Conditional** — as Open, plus a data-use grant, project `active` and a bound secret approval for any secret | **Conditional** — `BATCH_RESEARCHER` plus a data-use grant; approved pinned software and an approved job input; code enters only through the `job_input` request | **Conditional** — as Locked, on a dedicated deployment |
| Submit an agent run or agent job | **Yes** — agent principal with a sponsor and a recorded mission (the stated purpose and limits of its work); agent scope checked | **Conditional** — as Open, plus instance `EDITOR` reach through the sponsor and project `active`; the agent acts under the sponsor's data-use grants and stops when they lapse | **No** — no runtime agents | **As Locked** |
| Read, list or cancel a job; read run records | **Yes** — the job's submitter and project members with `EDITOR` or `VIEWER`; organisation managers and resource-pool managers for inventory | **Yes** — as Open | **Yes** — `BATCH_RESEARCHER` and the project's owners; organisation and resource-pool managers for inventory | **As Locked** |
| Read job process logs | **Yes** — job members | **Conditional** — platform status lines are visible; process output leaves through the `job_log` airlock | **Conditional** — `job_log` requests only; no dry run and no other debug channel | **As Locked** |
| Dry run a job on synthetic data | **Yes** — instance `EDITOR`; synthetic data only | **Yes** — instance `EDITOR`; synthetic data only | **No** — no debug channel; `job_log` requests only | **As Locked** |
| Promote a run output | **No** — ordinary file operations | **Conditional** — a human promotes exact selected outputs into the project, where they stay; never automatic; never by an agent. Output leaves only through an output request | **Conditional** — `BATCH_RESEARCHER` promotes exact outputs by the name shown (platform-assigned while the output-name flag is on) into project files, still without reading them; output leaves only through a request reviewed by two checkers | **As Locked** |
| Pause automated work | **Yes** — a platform operator pauses one principal, one organisation or the whole deployment; an organisation manager pauses one principal or its own organisation; new submissions and dispatches are refused | **As Open** | **As Open** | **As Open** |
| Protective freeze (§5.1 item 9) | **Yes** — two platform operators freeze a project or a whole tenant; stops running work, revokes live links, applies the preservation hold; tenant notified at once; lifts after 24 hours unless the tenant declares an incident; no decision power and no data access | **As Open** | **As Open** | **As Open** |
| Budgets | **Yes** — a budget is a hard cap: work stops when it is reached, and a budget stop never suspends the project | **As Open** | **As Open** | **As Open** |
| Placement and capacity | **Yes** — shared clusters, pools and node pools | **Yes** — shared-cluster placement on a class with Controlled evidence | **Yes** — isolated storage and approved placement | **Yes** — dedicated deployment and per-plane documented custody |
| Approve a software or image request | **Yes** — the platform operator (§5.1 item 6) | **Conditional** — two decisions: the project manager or project owner confirms the need, and the organisation's image manager approves the security risk; the platform operator may add a recommendation; never the requester or an agent. Environments are built and checked in Open and enter Controlled as an image through this route | As Controlled, and the approved image joins the approved, pinned list | **As Locked** |
| Build or install an environment over the network | **Yes** — ordinary Open build, checked before it leaves Open | **No** — environments are built in Open and enter as images through the software and image route | **No** — approved, pinned images only | **As Locked** |

Session logs are project data. Their content needs a data-use grant, and at
Controlled it is visible only inside the running sidecar session. Outside it,
people see platform status lines only: start, stop, exit state and size.

**Job members** are the project members who hold the instance role for the job and, at Locked and above, the space's `BATCH_RESEARCHER` holders.

### 6.5 Evidence, audit, roster and platform operator access

| Action | Open (L0) | Controlled (L1) | Locked (L2) | Enhanced (L3) |
| :--- | :--- | :--- | :--- | :--- |
| Read the organisation audit trail | **Yes** — organisation manager, `AUDITOR` or `BREAK_GLASS_REVIEWER` | **Conditional** — the same readers, scoped to the organisations and resource pools they cover; never across tenants | **As Controlled** | **As Controlled** |
| Read the governance view | **Yes** — organisation manager, `AUDITOR` or `BREAK_GLASS_REVIEWER` | **As Open** | **As Open** | **As Open** |
| Read a space audit slice or roster | **Yes** — organisation manager, `AUDITOR`, `BREAK_GLASS_REVIEWER` or `ROSTER_VIEW` | **Conditional** — as Open, or a live space TRE role | **As Controlled** | **As Controlled** |
| Read usage and personnel reports | **Conditional** — resource-pool `MANAGER` or account manager, for pools they cover only | **As Open** | **As Open** | **As Open** |
| Read a decision receipt | **No** — ordinary records | **Conditional** — the requester sees the full receipt; tenant auditors and managers see the tenant projection without recipient email; never the platform operator | **Conditional** — as Controlled, including both checker decisions | **As Locked** |
| Read legal metadata | **Conditional** — `LEGAL_METADATA_READ` at the exact scope, or `ORG_OVERSIGHT` at the owning organisation; metadata only | **As Open** | **As Open** | **As Open** |
| Request and approve break-glass access | **As Controlled** | **Conditional** — a platform operator requests; a different person approves; read and repair only; ticket, one target connection, one tenant, expiry, maximum window of one hour (a longer need is a new request with a new second approval); the tenant is notified through its `BREAK_GLASS_REVIEWER` or, where none is nominated, its organisation managers; every action recorded | **Conditional** — as Controlled; the tenant may opt in to approval by its `BREAK_GLASS_REVIEWER` before access | **Conditional** — as Controlled, with the `BREAK_GLASS_REVIEWER`'s approval before access, a maximum window of 15 minutes, access limited to the operations named in the ticket; the only exception is the Enhanced emergency exception below |
| Sign off a cluster class's evidence record | **Yes** — two named people: the platform operator's security lead and a second platform operator engineer who did not collect that evidence. At 90 days a sign-off goes stale. A material change also makes it stale: a change to a component the evidence record lists as relevant to a control. Feeds that carry their own freshness evidence, such as malware signatures and vulnerability databases, are not material changes; their freshness is itself a monitored control. A material change opens a 7-day re-sign window, during which work continues, the verdict shows "re-sign pending" and an alert is raised. Stale evidence refuses new starts on the class. It never removes the placement of running work and never suspends a project. Stale evidence never shows as enforced | **As Open** | **As Open** | **Yes** — as Open, and the tenant's `BREAK_GLASS_REVIEWER` signs an attestation of receipt on the evidence record as third signatory (received and reviewed, not verified), which is mandatory at Enhanced. The attestation is due within 30 days of each sign-off; after that, the evidence counts as stale for that deployment. Dedicated deployments can add independent assurance, shown on the verdict page |
| Audit retention | **Yes** — audit rows stay in the production database for 90 days, then move to a write-once, encrypted archive; the partition is dropped only after the archived copy is verified against the recorded chain head; minimum retention is 1 year; authentication, clipboard and transfer attempts and pauses are kept 1 year; access-control changes, data access and egress, invitations and requests, refusals and failures, and agent and machine actions are kept 3 years; decisions, governance assignments, agreement changes, level and enforcement changes, break-glass and privileged access, and deletion and close-out are kept 7 years; a tenant may extend any period; airlock and import records move to the archive with their audit rows | **As Open** | **As Open** | **As Open** |
| Privileged infrastructure access (cluster, storage, database, log store, backups, table store) | **Conditional** — no standing access; granted on demand for a ticket, approved by a second person, time-limited and recorded; the tenant is notified when it reaches their data | **As Open** | **As Open** | **Conditional** — as Open, on the dedicated deployment, with the `BREAK_GLASS_REVIEWER`'s approval before access and the Enhanced break-glass limits, or the Enhanced emergency exception (§6.5) |
| Review break-glass acknowledgements and contests | **Conditional** — organisation manager or `BREAK_GLASS_REVIEWER`, who can end a live platform operator grant at every level; removing the last `AUDITOR` or `BREAK_GLASS_REVIEWER` needs `ORG_OVERSIGHT` co-approval at Locked and above (§9) | **As Open**; a contest opens an incident review | **As Controlled** | **As Controlled** |
| Read the platform operator trail | **Conditional** — the platform operator reads the platform's own trail; reading a tenant's trail needs break-glass, which is read and repair only, with notice to the tenant, and is recorded in that trail | **As Open** | **As Open** | **As Open** |
| Export audit evidence or feed a SIEM | **Conditional** — tenant-configured destination; daily encrypted export and cursor pull | **Yes** — every tenant with a space at Controlled or above has a customer-owned destination or pulls the export; a platform bucket can be added but never counts as the off-platform copy. A tenant on the customer-pull export counts as holding it only while its pulls are current; no pull for 7 days raises an alert to the tenant | **As Controlled** | **As Controlled** |
| Read the key-custody map and subprocessor register | **Yes** — deployment documentation | **Yes** — in-product map of custody per data plane | **As Controlled** | **Yes** — per-plane encryption with documented custody; customer-managed keys where they cover the whole in-scope storage set |
| Read a deletion or close-out record | **Conditional** — where a close-out ran | **Yes** — eight per-plane disposition rows and the key disposition, each signed by the custodian and the platform operator; residual-until dates; executor and close-out record | **As Controlled**, plus disposition decisions | **As Locked** |
| Verify the audit chain | **Conditional** — chain status and capture-start date; the chain is tamper-evident and verified daily. Chain heads are published to the customer daily. Someone who can rewrite rows and recompute the chain defeats this check. A failed verification flags the failed range and export continues; a receiver checks that each chain head extends the last | **As Open** | **As Open** | **As Open** |

Break-glass requests move through `requested`, then `approved` or `denied`. An approved grant can be `revoked` before its window ends. Neither has a requester withdrawal or a return for changes.

`ORG_OVERSIGHT` is decision authority, not an evidence reader, at every level.
Audit and governance evidence stays with `AUDITOR`, `BREAK_GLASS_REVIEWER` and
organisation managers. A platform operator cannot read a decision receipt through any product route, including break-glass. Database access under the privileged-access register is recorded and notified (07 §7.4). It reads a tenant's
audit rows only through break-glass, which is read and repair only. Otherwise it reads only the platform's own trail.

**Enhanced emergency exception.** At Enhanced, break-glass and privileged
access start without the `BREAK_GLASS_REVIEWER`'s prior approval only under
this exception: two platform operators approve; the reviewer is notified at
once; access is limited to the operations named in the ticket and to the
15-minute window; the use is reviewed with the tenant within 24 hours; and
every use is counted and logged on the verdict page. It never covers a control
bypass, and there is no other route around the reviewer's approval.

**Control bypass.** Only the cluster-level enforcement controls that the
evidence record marks as bypassable (for example the admission policy during
an upgrade) may be bypassed. A bypass is second-approved, time-boxed and
tenant-notified; while it lasts, the verdict shows the control as "not
enforced", and every bypass is kept in the class's bypass history on the
verdict page. At Enhanced, and at Locked where the tenant opted in, a bypass
that could reach tenant data needs the `BREAK_GLASS_REVIEWER`'s approval before
it starts, as break-glass does. These are never bypassed: the session
copy-out block, airlock checks, separation-of-duties checks, MFA, default-deny
egress and the reviewer's prior approval.

## 7. Lifecycle: projects, dataset spaces and level changes

### 7.1 Project-state gate

Every protected action passes through one level-aware state gate,
`assert_protected_work_allowed`. The protected set is `start_app`,
`create_instance`, `write_file`, `upload_file`, `submit_import`,
`submit_export`, `release_output`, `submit_run`, `submit_job`,
`promote_output`, `create_snapshot`, `copy_space` and `clone_file`.

Each row gives the stored value and, where it differs, the name users see.
Project states move `draft → submitted → active | refused | withdrawn`, then
`active ↔ suspended`, `closing` through close-out (§7.4), and `closed` as
terminal.

| Project state | Ordinary protected actions (start, write, upload, import, run, job, snapshot, copy, clone) | `promote_output` | `submit_export` and `release_output` | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **No project** | Open: **Yes**; Controlled and above: **No** | Open: **Yes**; Controlled and above: **No** | Open: **Yes**; Controlled and above: **No** | At Open, a space without a project works as ordinary Nuvolos. Above Open, no project means no protected work. |
| **`draft`** — Draft or requested | Open: **Yes**; Controlled and above: **No**, except the pre-activation acts in §7.2 | Open: **Yes**; Controlled and above: **No** | Open: **Yes**; Controlled and above: **No** | An Open draft is a dormant governance record, not an activated project. |
| **`submitted`** — Awaiting decisions | **No**, except the pre-activation acts in §7.2 | **No** | **No** | Approval is pending. |
| **`active`** | **Yes** | **Yes** | **Yes** | Normal working state. |
| **`suspended`** | **No** | **No** | **No** | The project is frozen (§7.3). |
| **`closing`** — Close-out requested | **No** | Entered from `active`: **Yes**. Entered from `suspended`: **No** | **Conditional** — `submit_export`: **No**, every output request is submitted before close-out is requested. `release_output`: only the requests named in the wind-down condition, and only when close-out was requested from `active` | Entered from `suspended`, the freeze continues. A pending output request blocks the close-out request. |
| **`closed`** | **No** | **No** | **No** | Terminal. |
| **`refused`** | **No** | **No** | **No** | Terminal. |
| **`withdrawn`** | **No** | **No** | **No** | Terminal. |
| **Unrecognised state** | **No** | **No** | **No** | Fail closed. |

Points to read carefully:

- **Open is the only level-dependent case.** At Open, the no-project and
  `draft` rows allow work, because Open is ordinary Nuvolos. At every TRE
  level they deny it, apart from the pre-activation acts.
- **Release and job submit are protected actions.** A suspended or closed
  project neither releases output nor starts a job. Suspension revokes the
  project's live delivery links, and the door re-checks project state at every
  redemption.
- **Requesting close-out is not a protected action**, so a suspended project
  can request it. Doing so never lifts the freeze.

### 7.2 Set-up before activation

These acts touch no data, so they are allowed while a project is `draft` or
`submitted`, at every level:

- create an empty instance;
- send invitations (the resulting roles and grants stay pending until the
  project is `active`);
- assign checkers, under the rule in §5.3;
- map resources to the space.

Mounts, data-use grants, sessions, runs, jobs and imports into the project
wait for `active`. Activation references approved dataset versions, which are
published in dataset spaces and, at Locked and above, admitted to the project for each dataset new to it (§7.5).

### 7.3 Suspension and the freeze

The platform suspends a project automatically when:

- its agreement expires or is terminated;
- an access review fails;
- an incident is declared on it, by an organisation manager or the
  `BREAK_GLASS_REVIEWER`;
- its resources stop, meaning the project loses its resource-pool mapping;
- two platform operators apply a **protective freeze** after detecting a
  compromise (§5.1 item 9);
- an emergency level raise expires unconfirmed (§6.2).

Stale evidence never suspends a project: it refuses new starts on the class
and leaves running work in place (§6.5). A budget stop never suspends a
project either. It stops every write, application run and job run, and
anything else that reads or writes the project's data, until the budget
allows work again; it never deletes anything.

A suspended project is **frozen**:

- no protected action starts;
- running sessions, runs and jobs are stopped;
- live delivery links are revoked;
- these clocks pause: the output request long-stop, the release window, the
  re-issue window and the import request expiry. The link ceiling does not
  pause; an output whose ceiling passed during the suspension needs a new
  request after resume;
- a **preservation hold** keeps logs, home folders and records: nothing is
  cleaned up or deleted while the hold lasts, including the home-folder
  cleanup that normally follows a revocation.

Reviews already in progress may finish, but nothing is promoted or released.

**Resuming.** A protective freeze lifts by itself after 24 hours unless the
tenant declares an incident. Every other suspension ends only with a recorded
decision by an independent project approver (§8), and only when the reason for
it is cleared:

| Suspended because | Before resume |
| :--- | :--- |
| Agreement expired or terminated | An effective agreement version is recorded. |
| Access review failed | A new access review has passed. |
| Incident declared | The incident is closed by whoever declared it, or by another `BREAK_GLASS_REVIEWER` or organisation manager. |
| Resources stopped | The resource-pool mapping is restored. |
| Emergency raise expired | The ordinary level decision is taken (it can be taken while suspended). |


### 7.4 Close-out sequence

Close-out runs in one order. Each step is recorded. The close-out record
moves through `requested`, `approved`, `executing` and then `executed` or
`failed`; those states run inside the project state `closing`.

1. **Request.** A project writer requests close-out, from `active` or
   `suspended`. A request is accepted even when the agreement has expired or
   been terminated. A request is refused while any output request is pending, so every output request is submitted before close-out is requested. The project enters `closing`.
2. **Dispositions.** The request records one disposition for each of the
   eight close-out planes (`instance_files`, `tables`, `bulk_storage`,
   `snapshots`, `backups`, `external_store`, `logs`, `staging`) and a key
   disposition.
3. **Signatures.** The custodian and the platform operator sign each
   disposition row and the key disposition, attesting the plan. Signing comes
   before approval, while both still hold their roles.
4. **Approval.** An independent project approver approves or rejects. At
   Enhanced, a second authorisation by another independent project approver
   is also needed. The approval records the **wind-down condition**: the
   output requests, if any, that may still be released during `closing`. A
   wind-down release exists only when close-out was requested from `active`.
   A rejection returns the project to the state it was in before the request.
5. **Execution.** A human `CLOSEOUT_EXECUTOR`, who is not the decider,
   revokes space roles, data-bearing grants and agent keys, stops sessions,
   runs and jobs, and carries out each disposition. The executor's own grant is revoked last, at deletion. A shared-mode home folder is never cleaned up. A failed execution is
   recorded, the project stays in `closing`, and execution is retried.
6. **Verification.** One check is recorded for each plane and each step.
   Organisation-scoped access that still reaches the space is listed for the
   organisation manager to resolve.
7. **Closed.** The project becomes `closed` when every check passes.
8. **Deletion.** The executor deletes the closed space. The delete actor is
   never the close-out decider.

### 7.5 Dataset spaces

A dataset space holds a curated data asset, not a working environment. It has
its own record and gate, owned by its custodian, with three states:

| Dataset-space state | Allowed |
| :--- | :--- |
| **`active`** | Import requests, version approval and publication, conditions changes, and close-out of the dataset space. |
| **`suspended`** | Nothing new is imported or published; existing published versions stay mounted only where their conditions and data-use grants still hold. Conditions can still be changed or revoked. |
| **`closed`** | Terminal; versions are retired and the close-out record lists any residual copies. |

The controller representative and information asset owner duties attach to
the dataset space. Its imports follow the import airlock. A dataset space has a
named **data steward**, who submits import requests into it and is never the
custodian who decides them. The custodian approves each version, and the
version is then published in the dataset space: one immutable version that
every project with access can mount.

**New-dataset admission** is a project decision, not a dataset-space one. At
Locked and above, before a dataset new to the project is first mounted in it,
and before any data-use grant for it is issued there, the project's own
`DATA_OWNER` admits it into the project. A project at Locked or above activates
only when every dataset new to it has been admitted. At Enhanced the custodian
and the admitting data owner are two different people. Later versions of an
admitted dataset need no new admission unless the asset-owner conditions have
changed since.

Conditions exist before the first mount; "no conditions" is an explicit
recorded choice. A change or revocation of conditions notifies the data owner,
suspends dependent data-use grants until the controller representative agrees
again, and freezes the project instances that mount the dataset until the
custodian has reviewed them. Where the permitted data differs between people,
they work in separate spaces: one space never mixes people who hold grants for
different datasets.

### 7.6 Level changes

A level goes up with re-approval and never down in place (§4). A raise
re-checks every **standing export arrangement** — any approval that lets
content leave without a new decision: egress-ledger entries, model-provider
entries and live delivery links. Each is re-approved under the new level or
ends.

| Object | Raise to Controlled | Raise to Locked | Raise to Enhanced |
| :--- | :--- | :--- | :--- |
| Running sessions | Stopped; restarted only through the sidecar | Stopped; no researcher sessions | Not carried over |
| `BATCH_RESEARCHER` | — | Held by researchers who work through jobs only | Re-granted in the destination space |
| Instance editor roles | Kept; data work also needs a data-use grant | Kept but no longer allow data work; researchers need `BATCH_RESEARCHER` | Re-granted in the destination space |
| Data-use grants | Issued after re-attestation | Kept where re-attestation confirms their conditions | Re-issued in the destination space |
| Egress-ledger entries and model providers | Open egress ends; destinations and providers must be approved into the ledger | All end; no outside egress | All end |
| Agents and agent keys | Kept within the Controlled rules, with 12-hour keys | Stopped; keys revoked | Stopped; keys revoked |
| Live delivery links | — | Revoked | Revoked |
| Pending requests and lower-level approvals | — | Pending output requests return to `in_review` under two checkers; earlier checker approvals are reviewed again | Not carried over |
| Existing project content (instance files, tables, home folders) | Emergency raise: frozen as "unattested", with no reads or mounts, until a custodian attests it through an in-place import or it is deleted. Ordinary raise: named in the re-attestation | As Controlled | Moves only by space-to-space transfer |
| Placement | Same cluster class, if its evidence covers Controlled | Same cluster class with isolated storage, if its evidence covers Locked | Migration to a dedicated deployment |

Raising to Enhanced is a governed migration: a new space is created on the
dedicated deployment, approved material moves by space-to-space transfer, and
the old space is closed out. In a **space-to-space transfer**, the release's
recipient is the destination space's import quarantine, never a person's
device.

### 7.7 How many people a project needs

The separation rules in §8 bind people, not roles: one person may hold several
roles unless an invariant forbids it. A project needs people in three places:
inside the project, on the dataset side, and in the organisation. The table
gives the project-side minimum.

| Level | Project-side minimum | Typical | Example with the minimum |
| :--- | :--- | :--- | :--- |
| Controlled | 3 | 6 | A: researcher and project manager. B: project owner and data owner. C: checker and custodian (or a custodian from the organisation's pool). |
| Locked | 4 | 6 | As Controlled, plus D: second checker. A holds `BATCH_RESEARCHER`. |
| Enhanced | 4 | 6 | As Locked, with D also custodian (never B, who admits datasets) and C as workspace administrator (never the project owner or manager). |

Outside the project, every TRE project also needs:

- **Dataset side:** a controller representative and an information asset
  owner (one person may hold both, but never B), and a data steward for
  imports (never the deciding custodian).
- **Organisation:** an organisation manager who holds none of the project's
  roles and appoints them (nobody appoints themselves), and a separate
  `ORG_OVERSIGHT` holder (§8 invariant 27). At Enhanced, a
  `BREAK_GLASS_REVIEWER` is also nominated. The organisation manager or the
  `ORG_OVERSIGHT` holder acts as independent project approver.

An organisation may pool checkers and custodians across its projects, so a
small research group can draw them from a shared team.

### 7.8 Small-team route

A team too small for the rules above may use the **small-team route**, at
Controlled and Locked only, never at Enhanced. It allows exactly these merges,
each through a named flag:

| Flag | What it allows |
| :--- | :--- |
| Manager as custodian | The organisation manager also acts as the project's custodian. |
| Owner as researcher | A sole project owner who is also a researcher approves their own data-use grant. |
| Requester-side checker assignment | A holder of `EDITOR` or `BATCH_RESEARCHER` in the space assigns the checkers. |

No flag ever merges a requester with the checker of the same request, a
close-out decider with the executor or delete actor, or any tenant role with a
platform operator.

The flags are set when the project is created and cannot be changed or removed
afterwards. The project record, its verdict page, its decision receipts and
its close-out record show which merges were used. The platform marks the
project as a small-team project and never lifts the mark, even if the team
later grows.

## 8. Separation-of-duties invariants

Each invariant holds at every level where it applies. Where Locked and
Enhanced add to it, the last column says how.

| # | Invariant | Rule | At Locked and Enhanced |
| :--- | :--- | :--- | :--- |
| 1 | A requester never decides their own request | The project proposer, submitter, level requester, close-out requester, import requester and export requester, and anyone they nominated (as invariant 23 defines it), are each refused as decider. An agent's sponsor counts as the requester when the agent requests. Airlock authors, submitters and sponsors never decide. A break-glass requester never approves. | Same. |
| 2 | A checker is assigned, eligible and human | Active assignment for the request kind; a live human tenant member or eligible guest (§3); never `m2m`; the platform operator flag is not eligibility; self-assignment refused. Requester-side assignment is allowed only through the small-team route (§7.8). | Two distinct people, never two logins of one person. |
| 3 | A checker is not the author, submitter, sponsor or run principal | Person-level separation on both effective and real identity; run owner and sponsor resolved from the run principal. | Same. |
| 4 | A checker decision never releases | A decision is recorded on its own. Release is always a separate act. At Controlled, a checker may release only as a data-owner-backed `RELEASE_AUTHORITY` holder who is not also the source approver. | Neither checker releases. |
| 5 | A requester never releases | Real and effective identity both checked. | Same. |
| 6 | Release needs a current source approval bound to the request fingerprint | Exact-space `DATA_OWNER` only; a changed request needs a new approval. | Same; the owner or delegate is never a checker. |
| 7 | Release authority is data-owner-backed | The approving owner releases, or an exact-space `RELEASE_AUTHORITY` nominated by a live human `DATA_OWNER`. No organisation-scope release authority. | A delegate releases only if not a checker. |
| 8 | The deciding checker is never also the source approver | Enforced at person level, across impersonation. | Same. |
| 9 | An import is decided by a human who did not request it | `CUSTODIAN`, real and effective, who is never the requester or the data steward who submitted it; never an agent, `m2m` or system. | Locked: before a dataset new to the project is first mounted there, the project's `DATA_OWNER` gives new-dataset admission. Enhanced: as Locked, and the custodian and the admitting data owner are two different people. |
| 10 | Access, conditions and versions are three separate decisions | The controller representative agrees access, the information asset owner sets conditions and the custodian approves each version. The data owner takes none of the three. A version is never approved by its creator, its requester or a machine. A change or revocation of conditions suspends dependent data-use grants until the controller representative agrees again. | Same. |
| 11 | A level requester never decides; an emergency approver is distinct | Requester refused at person level; the emergency creator is never the second approver; the second approver's identity must match the named approver; both acts run on the guarded platform operator route. The emergency raise goes from Open to Controlled or from Controlled to Locked, on the same cluster class, for a space with a project record that is not `draft`; never from Locked or Enhanced; it lasts 72 hours. | Same. |
| 12 | The close-out decider is never the executor or the delete actor; execution is human | Requester ≠ decider; decider ≠ executor; decider ≠ delete actor; the executor deletes the closed space; the custodian and the platform operator sign each plane's disposition row and the key disposition before approval; agents, `m2m` and system refused. | Owner and data-owner dispositions added at Locked; a close-out legal disposition where policy requires one. Enhanced: approval needs a second authorisation by an independent project approver. |
| 13 | Nobody grants themselves a role, grant or governance duty | Person-level check across second logins and impersonation; target is a live human tenant member or eligible guest (§3); holder acceptance required. | Enhanced: a grant that widens access needs a second authorisation. |
| 14 | A checker assigner never assigns themselves | Person-level, across impersonation. Requester-side assignment exists only through the small-team route (§7.8). | Two distinct people. |
| 15 | Platform operator access is granted on demand, second-approved and recorded | No standing privileged access. Break-glass inside the application, and the same rule for every infrastructure path (cluster, storage, database, log store, backups, table store; see 07 §7.4): ticket, second approver, expiry (a maximum window of one hour; 15 minutes at Enhanced), record, and tenant notice when the access reaches the tenant's data. | Enhanced: the `BREAK_GLASS_REVIEWER` approves before access (invariant 26); 15-minute maximum window and operations limited to the ticket; the Enhanced emergency exception (§6.5) is the only exception. |
| 16 | A platform operator takes no tenant governance decision | The platform operator flag never grants a tenant governance role, grant or duty. The listed exceptions are the platform-scope grants (§5.1 item 2) and the creation of an organisation manager at onboarding or by manager recovery under the safeguards in §9 (§5.1 item 1). The closed list of acts inside a tenant is in §5.1: item 8 is a countersign on the operations plane, which never replaces a tenant approval, and item 9, the protective freeze, carries no decision power. When the real actor holds the flag, the kernel refuses every decide, approve, release, grant, checker-assignment and receipt-read action, including under break-glass impersonation. The one exception is Open, where a platform operator may decide software and image requests, because Open is ordinary Nuvolos (§5.1 item 6). | Same: the platform operator never decides a software request at a TRE level. |
| 17 | Two independent checkers both approve an output | — | Both approve before release is possible. A disagreement returns or rejects. One approval releases nothing. |
| 18 | Whole job input is approved by someone outside the job | — | One assigned `job_input` checker, who is not the requester, sponsor or runner, approves. A change of one byte or of the image invalidates the approval. Reruns and retries resume only under the same approved input and image digest. |
| 19 | Technical administration is separate from project management | — | Enhanced: holders of `WORKSPACE_LIFECYCLE`, or resource-pool `MANAGER` over the project's pool, do not hold `PROJECT_OWNER` or `PROJECT_MANAGER` in that project. |
| 20 | Legal and DPO duties do not approve platform actions | `DPO` and `LEGAL_REVIEWER` read metadata and record legal checkpoints; they never decide a project, import, export, level change or close-out. | Same. |
| 21 | A Locked researcher never reads content before release; review access is not data access | — | `BATCH_RESEARCHER` sees run records, status lines, output sizes, exit state, the job's disclosure report, and output names, which are anonymised when the space's output-name anonymisation flag is on (the default at Locked and Enhanced). They promote outputs by name without reading them. Sizes, exit state and check outcomes, and output names when the flag is off, are listed residual channels (07 §7.5). Content reaches them only through release. Checkers hold review access to content under review. |
| 22 | Software is approved by two people at TRE levels | At Controlled and above, a software or image request needs two decisions. The project manager or project owner confirms the research need, and the organisation's image manager approves the security risk. Neither decider is the requester, an agent decides nothing, and the platform operator may add a recommendation but never decides. | Locked and Enhanced: the approved image joins the approved, pinned list. |
| 23 | Independent project approver | A live `PROJECT_OWNER`, an `ORG_OVERSIGHT` holder or an organisation manager. Whoever acts is never the proposer, requester or submitter, nor anyone the proposer, requester or submitter nominated. "Nominated" means a direct nomination or grant that is still live; an agent's sponsor counts as the requester when the agent requests. Project activation, level raises, resume decisions, close-out approvals and the Enhanced second authorisation use this role. | Enhanced: the second authorisation is given by another independent project approver. |
| 24 | Three people stand behind every egress destination and model provider | The project's `DATA_OWNER` and `PROJECT_OWNER`, two different people, approve each egress-ledger entry and each model provider. Each also needs the information asset owner's conditions that permit it, or the controller representative's recorded authorisation, from a third person who is neither of them. There is no lighter class of destination. | Same; Locked and above have no egress. |
| 25 | A failed statistical check passes only on a recorded exception | A failed threshold, dominance or differencing check on an output request sends it to `in_review`, flagged "statistical check failed: exception required". It passes only on the checker's recorded rationale plus the data owner's approval for that request. A check that did not run never passes, and malware, secret, integrity and file-type failures hold the request with no exception. An unselected staged file never blocks release; a coverage gap blocks. | Same. |
| 26 | Break-glass at Enhanced is approved before access | The `BREAK_GLASS_REVIEWER` can end a live grant at every level. | Enhanced: break-glass and privileged access that reach tenant data need the `BREAK_GLASS_REVIEWER`'s approval before access, with the Enhanced emergency exception (§6.5) reviewed afterwards. Locked: the tenant may opt in to the same approval. |
| 27 | Oversight is held apart from administration | In any organisation with a space at Controlled or above, `ORG_OVERSIGHT` is held apart from the organisation manager role. The holder of `ORG_OVERSIGHT` holds no organisation `MANAGER` role there, and the platform refuses a grant that would put both on one person. Approvals given under `ORG_OVERSIGHT`, including the ceiling of model providers and egress destinations (§6.3), come from that separate person; two organisation managers acting together cannot give them. | Same. |
| 28 | Small-team merges are fixed and visible | A project's small-team flags (§7.8) are set at creation, never changed, and never allow a requester to check their own request, a close-out decider to execute or delete, or a tenant role to be held with a platform operator. The project keeps the small-team mark for life. | Never at Enhanced. |
| 29 | Environments enter Controlled only as images | No package install and no interactive environment build over the network at Controlled. An environment is built and checked in Open and enters Controlled as an image through the software and image route (§6.4), with the image manager's security decision. | Same; approved, pinned images only. |

Edge cases stated plainly:

- The platform operator flag never makes someone checker-eligible. Assigning a platform operator
  who is not a tenant member fails eligibility. A platform operator is never
  invited as a guest.
- At Controlled and above, an explicit space-admin row carries no authority.
  Checker assignment, membership, lifecycle, deletion and custody work all
  sit with named grants and TRE roles.
- A custodian decides imports and approves dataset versions, but never
  source-approves an export, agrees access or sets conditions.
- A machine principal is refused even when it holds a grant. Close-out
  execution and every airlock decision and release are human-only.

## 9. Grant and revoke authority

Every assignment is exact-scope, identity-bound and recorded. Revocation is
recorded at the same scope and runs through the same governed path as the
grant. TRE roles, grants and governance duties are pending until the holder
accepts. An invitation is not a grant, and only the people who could grant an
invitation's roles can revoke or resend it.

| Assignment | Grant authority | Revoke authority | Limits |
| :--- | :--- | :--- | :--- |
| **Organisation role** | Organisation `MANAGER`; the platform operator sets the first manager at onboarding, or a new one by recovery (§9) | The same | No self-escalation. A TRE role never satisfies this route. |
| **Space or instance role at Open** | Space admin, `MEMBERSHIP_ADMIN` or organisation manager | The same | The named person accepts the invitation. |
| **Space or instance role at Controlled and above** | `MEMBERSHIP_ADMIN` or organisation manager, through invitation | The same, through the same governed path; revocation lists every derived role and grant for itemised decision | Identity-bound acceptance. Enhanced: a widening grant needs a second authorisation. |
| **`AUDITOR`, `BREAK_GLASS_REVIEWER`** | Organisation manager | Organisation manager | No self-grant; live tenant member; holder accepts. |
| **`DATA_OWNER`, `CUSTODIAN`, `PROJECT_OWNER`, `PROJECT_MANAGER`** | Organisation manager (for `PROJECT_OWNER` and `PROJECT_MANAGER`, the first holder; later holders by nomination below) | Organisation manager | No self-grant; live member of the space; holder accepts; an organisation manager holds `CUSTODIAN` only through the small-team route (§7.8). |
| **Data steward** (`DATA_STEWARD`) | Organisation manager | Organisation manager | Dataset-space scope; holder accepts; never the custodian who decides the import it submitted (invariant 9). |
| **`BATCH_RESEARCHER`** | `MEMBERSHIP_ADMIN` or organisation manager, through invitation | The same | Holder accepts; works only together with a data-use grant. |
| **Project role by nomination** | `PROJECT_OWNER` nominates a manager; `PROJECT_OWNER` or `ORG_OVERSIGHT` nominates an owner, with an oversight basis | Organisation manager | The nominee accepts; the nomination alone creates no authority. |
| **`DPO`, `LEGAL_REVIEWER`, `ORG_OVERSIGHT`, controller representative, information asset owner** | Organisation manager nominates | Organisation manager; the holder cannot revoke an active duty but may resign it (Resignation and recovery, below) | Active only after identity-bound acceptance. |
| **Airlock checker** | `MEMBERSHIP_ADMIN` or organisation manager; a holder of `EDITOR` or `BATCH_RESEARCHER` in the space only through the small-team route (§7.8) | The same | Never self; assignment creates neither eligibility nor release authority. |
| **`RELEASE_AUTHORITY`** | A live human `DATA_OWNER` of the same space nominates | Organisation manager or the nominating data owner; the holder may decline; expiry | Holder accepts; no self-grant; space scope only. |
| **`CLOSEOUT_EXECUTOR`** | Organisation manager or exact-space `MEMBERSHIP_ADMIN` | Organisation manager; the holder may decline; expiry | Holder accepts; no self-grant; never the close-out decider; never a grant manager; the grant lasts until deletion and is the last revocation. |
| **`MEMBERSHIP_ADMIN`, `WORKSPACE_LIFECYCLE`, `ROSTER_VIEW`** | Open: space creation set or automatic hand-out by role. Controlled and above: organisation manager grants by name; holder accepts | Organisation manager | No grant implies editor or data access. |
| **Data-use grant** | Issued by the platform in an `active` project when the controller representative's agreement, the project owner's approval of the person and every condition are in place | Lapses automatically when any condition lapses, and is suspended until the controller representative agrees again when dataset conditions change; the project owner or organisation manager can revoke it | Per person, project and dataset; never from a role alone. |
| **`LEGAL_METADATA_READ`, `ORG_OVERSIGHT`** | Acceptance of the governance duty | Revocation or expiry of the duty | Metadata or oversight only; never data or audit. |
| **Resource-pool `MANAGER`** | Platform operator at pool creation, pool invitation by an existing manager, or account manager | The same | Pool scope only; no project data access. |
| **Account manager** | Platform operator, through the platform grant route | Platform operator, through the same route | Account scope only. |
| **Platform operator** | Platform operator process | Platform operator process | Takes no tenant governance decision; acts inside a tenant only through the closed list in §5.1, with notice to the tenant. Break-glass needs a second approver and is read and repair only. |

Grant and revoke rules:

- **Person-level self-grant ban.** The platform compares both the real actor
  and the effective identity with the target. A second login or an
  impersonated session does not get around it.
- **Live human targets.** A TRE role, grant or governance duty always names a
  live human tenant member, or a guest for the roles and duties §3 allows
  guests to hold. A machine target is refused.
- **Holder acceptance.** New TRE roles, grants, project nominations and
  governance duties are pending until the named holder accepts. A pending
  assignment never authorises, and lists of assignments show pending ones
  separately. Pre-activation invitations stay pending until the project is
  `active` (§7.2).
- **Expiry.** Every assignment can carry a start and an end. It stops
  authorising at the end, and an expiry sweep records it as expired.
- **Explicit revocation.** Revoking an organisation role does not silently
  remove roles that were derived from it. At Controlled and above, the
  platform lists every derived role and grant and the administrator decides
  each one. Revoking access also stops the person's running Controlled
  sessions. Home-folder cleanup does not run under a preservation hold (§7.3), and a shared-mode home folder is never cleaned up.
- **No grant is an editor and no role is data access.** Only the data-use
  grant gives data access, and only together with a role that uses it. Review
  access is bound to one request and is not a grant.

**Resignation and recovery.** Any holder may resign a role, grant or duty. A grant ends at once. A role or duty that the level requires ends when a successor accepts or after 14 days, whichever is first, with notice at Controlled. At Locked and above, resignation of the last `AUDITOR` or `BREAK_GLASS_REVIEWER`, or of any reviewer at Enhanced, takes effect only when a successor accepts or `ORG_OVERSIGHT` approves it, and `ORG_OVERSIGHT` is notified; the 14-day rule does not apply to them. Removing such a holder follows the same rule: at Locked and above it needs `ORG_OVERSIGHT` co-approval, and at Controlled it needs notice only. Every such change is audited. While the seat is empty, the actions that need it are held (fail closed), and the project is not suspended. The last organisation manager's resignation takes effect only when a successor accepts. When an organisation has no live organisation manager, the deployment-agreement signatory requests a new one in writing. Two platform operators verify the request through a separate channel, against the signatory named in the deployment agreement, and create the manager as pending. The pending manager holds no authority during the 72-hour cooling-off period, and gains it only if no tenant contact contests the appointment before the window ends; a contest stops the recovery and opens an incident review. Every tenant contact (the reviewer, auditors and live duty holders) is notified at once. At Locked and above, the new manager's first appointments need `ORG_OVERSIGHT` co-approval. The act is recorded in the tenant's trail (§5.1, item 1). Projects keep running; actions that need an organisation manager wait.

## 10. Design principles

These principles are the test that every role, route and screen is measured
against.

- **One kernel, one catalogue.** Every route names one action. One catalogue
  defines every role and grant as a set of actions, and the kernel decides
  from it. What the catalogue says is what the platform enforces.
- **Exact scope.** Every assignment sits at platform, organisation, space,
  instance or resource-pool scope. Release authority exists only at space
  scope. A space role never satisfies an organisation check, and a TRE role
  never satisfies an organisation manager check.
- **Data access is one grant.** Only the data-use grant opens data, per
  person, project and dataset. Review access is recorded sight of content under
  review, bound to one request; it is not data access. No administrative or
  oversight role is data
  access.
- **Humans decide.** Agents, services and `m2m` principals never approve,
  check, promote, sign, release, decide custody or execute close-out.
- **Independence.** Requester, proposer and submitter ≠ approver for project,
  import, export, level and close-out. Checker ≠ author, submitter, sponsor or run principal.
  Assigner ≠ checker. Deciding checker ≠ source approver. Close-out decider ≠
  executor ≠ delete actor. Access, conditions and versions are three different
  people's decisions. At Locked and Enhanced, two distinct checkers both
  approve and neither releases.
- **One project gate.** Every protected action, including job submit and
  release, consults the same level-aware state table. Above Open, a missing or
  inactive project never fails open.
- **A ladder of four levels.** Open is ordinary Nuvolos. Controlled is
  governed interactive research. Locked is batch-only, with
  `BATCH_RESEARCHER`, a contained reviewer session and two checkers. Enhanced
  adds a dedicated deployment, tighter platform operator access, per-plane documented custody
  and separation of technical administration from project management.
- **Evidence over assertion.** Every decision produces a record and a receipt.
  Four levels exist. A deployment offers a level only on cluster classes with signed-off evidence for
  its controls.

### Design boundaries

The model is built for governed research, and it is clear about what lies
outside it:

- A person can still see what is on their screen. Session controls govern
  channels; they do not stop a camera or retyping.
- Files enter and leave through the airlocks. At Controlled, the channel
  register in [07](07_infrastructure.md) §7.5 lists the other governed routes:
  working-file upload, approved destinations and the model gateway.
- Where a space allows paste into a session, pasted content enters without an
  import check.
- Content sent to an approved model provider or egress destination is outside
  platform control once sent. The platform records what was sent and where.
- Name resolution is closed by level: at Locked and Enhanced an internal-only resolver refuses and logs external lookups, and at Controlled the resolver answers only for egress-ledger destinations. Jobs reach only the platform APIs on the closed list in the deployment agreement (07 §7.5).
- At Locked and above, the researcher sees platform-assigned output names while the output-name flag is on, and sees output sizes, exit state and check outcomes in every case; with the flag off, output names are residual too. These residual channels are listed in 07 §7.5.
- Once output is delivered, the recipient holds a copy. The platform records
  who received what and when; it does not reach into the recipient's systems.
- A recorded approval shows who decided and on what basis. It does not prove
  that the decision was lawful.
- Platform operators run the infrastructure. They reach protected data only
  through break-glass in the application or a privileged-access grant on
  infrastructure. Both need a ticket, a second approver, an expiry, a record and
  tenant notice. Break-glass is read and repair only. This access is recorded
  and notified to the tenant; it is not technically impossible.
- The audit trail is tamper-evident: daily verification detects any break in
  the hash chain. Someone who can rewrite rows and recompute the chain defeats
  this check. Audit records cannot be edited or deleted through the product; the
  only deletion is the verified partition drop.
