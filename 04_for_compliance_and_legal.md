# For Compliance and Legal

This document is for compliance officers, data protection officers, legal reviewers, auditors and information governance staff. It sets out what evidence a Nuvolos Trusted Research Environment (TRE) produces, how decisions are recorded, who holds authority, and what Nuvolos does not claim.&nbsp;

## The Five Safes and how Nuvolos maps to each

Nuvolos supports each of the Five Safes with a platform control, a record or a gate. Each safe also depends on duties that stay with the organisation.

| Safe          | What Nuvolos provides                                                                                                                                            | What the organisation must do                                                                                             |
| :------------ | :--------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------ |
| Safe people   | Unique accounts, multi-factor authentication through the identity provider, a role model, and training records that can gate sensitive access                    | Verify identity, run onboarding and training, and review access on a schedule                                             |
| Safe projects | One TRE project maps to one space. Project and dataset approvals gate access, and the roster shows why each person has access                                    | Decide eligibility and purpose, name the project owner and manager, and keep the agreement current                        |
| Safe settings | A protection level for each project: Open (L0) or Controlled (L1) in this release. Locked (L2) and Enhanced (L3) are target-state. At Controlled, the level applies to every instance, workload and data path in the project | Choose the level, confirm the network controls the deployment enforces, and approve any change of level                   |
| Safe data     | An import airlock that in this release records an evidence-only custody decision over an existing platform snapshot; it does not quarantine, run checks, publish a dataset or expose a read-only mount. Approval binds one decision-only dataset-version record, not a publication. Quarantine, assisting checks and a published read-only dataset are target-state | Appoint the custodian, obtain the data controller's agreement, and set the conditions of use                              |
| Safe outputs  | An output airlock that stages exact bytes, freezes a checksummed manifest, runs advisory disclosure checks, and leaves the decision to a person                  | Appoint eligible output checkers, name the release authority, and set a policy for outputs that cannot be checked by hand |

> **Release availability.** This release offers Open (L0) and Controlled (L1)
> only. Locked (L2), Enhanced (L3), researcher batch mode, contained reviewer
> sessions and L2/L3 dual control are **target-state and not offered**.
> Paragraphs marked *Target model* describe them; do not rely on them until the
> deployment's profile statement records the capability.

The machine-readable `tre.deployment-limits/v1` profile carries these as `tiers`, `batch_mode` and `l2_l3`.

> **Status: [NOT IN THIS RELEASE] — import intake.** This deployment records an
> import request as an evidence-only custody decision over an existing, live,
> non-development platform snapshot. It does not quarantine or copy bytes, run
> or gate checks, execute intake, publish a dataset or expose a read-only mount.
> External upload, URL fetch and object-store attach are refused. Approval
> records the decision and binds one decision-only dataset-version record to
> the snapshot and request digest; that record is not a publication or a mount.
> These are target-design capabilities.

&nbsp;

*Target model (not in this release).* Locked (L2) runs batch work only. It has no interactive researcher sessions, no internet access, no outside model or API calls and no runtime agents. Enhanced (L3) is Locked plus a dedicated deployment, tighter operator access, and per-data-plane encryption with documented key custody.

### Limits

- Nuvolos raises a level only with re-approval. It never lowers a level in place; a move to a lower level needs a new space and an airlock migration of approved material only.  
- Nuvolos does not block screenshots, retyping, or copying by a person who can already see the data. L2 and L3 mitigate this by disallowing interactive interaction with data.  
- Enhanced is not operator-blind, not an air gap, and does not use confidential computing.  
- Residency, retention and key custody are set per deployment. Nuvolos does not offer one universal figure.
- The machine-readable `tre.deployment-limits/v1` profile, published by the verdict page, is the deployment's limit statement. This guide cites the keys `tiers`, `import_planes`, `intake`, `checks`, `batch_mode`, `l2_l3`, `software_request`, `master_encryption` and `tenant_scope`, plus `checker_content=available` (read-only inline checker view, no download), `grant_expiry=available` (start/end windows are enforced by resolvers and activation), and `clipboard_coverage=partial` (KasmVNC covered; Guacamole and web-IDE channels uncovered). Where a paragraph says "per deployment", that key records the value.

## Controlled (L1) session and transfer controls

In Controlled (L1), covered interactive applications are not served directly to a browser on the user's device. A remote-desktop sidecar sits between each covered application and the user. The sidecar is the only part of a covered workload that the user can reach. Channels without a server-side control point — Guacamole and direct web-IDE iframes — are uncovered because the browser owns the clipboard.

> **Status: [PARTIAL] — session controls.** Copy-out is blocked by default on
> covered KasmVNC sidecar channels. A space may explicitly record
> `copy_out_mode=capped`, bounded by the deployment cap; the default is not
> capped. Guacamole and direct web-IDE iframes are uncovered because the
> browser owns the clipboard. Paste-in follows the per-space policy
> (`block`, `limit` or `allow`); `limit` is bounded by `paste_max_bytes`, or by
> the deployment-wide per-operation cap when the space records no byte cap.
> Clipboard audit records one content-free row per attempt with
> `outcome=allow|deny`, direction and size. A contained reviewer session and
> L2/L3 dual control are target-state.

The `l2_l3` key in `tre.deployment-limits/v1` records the target-state status.

In this section, session means the interactive application session that the sidecar renders, not a platform sign-in session.

The session works in four steps:

1. Each interactive application runs in its own container. Interactive applications follow this pattern where a server-side control point exists. Nuvolos lists web IDEs and browser surfaces without one as uncovered.  
2. A named, owned, unprivileged sidecar in the same workload renders the application. Web applications appear in an isolated browser. Desktop applications appear in a desktop session.  
3. The sidecar streams the screen to the user. The application listens only inside the workload, and no direct application address is exposed.  
4. On covered channels, clipboard and transfer attempts are checked against the session settings and logged. Check deployment evidence for channel coverage.

| Control                                                              | Default                                  | Who can change it                                                  |
| :------------------------------------------------------------------- | :--------------------------------------- | :----------------------------------------------------------------- |
| Copy-out from the application session to the user's device           | Blocked by default on covered KasmVNC channels; a space may record a capped mode, bounded by the deployment cap | Space clipboard policy (recorded)                                  |
| Paste-in to the session                                              | Allowed up to the space policy and its byte cap, and logged | Space clipboard policy (block, limit or allow)                     |
| File transfer, in both directions                                    | Blocked. Files move through the airlocks | Not configurable through the clipboard policy                      |
| Downloads and printing from the isolated browser inside the workload | Disabled                                 | Not configurable through the clipboard policy                      |
| Direct application address                                           | Not exposed                              | Not configurable through the clipboard policy                      |

On covered channels, clipboard and transfer audit entries record direction, size and outcome, never content. Deployment evidence must identify covered channels.

**Example (covered channel).** A researcher works in a notebook rendered through KasmVNC in Controlled (L1) and tries to copy a result to a laptop. Copy-out is blocked by default, and the audit trail records an allow or deny attempt with direction and size, never content. Paste-in is allowed only up to the space policy and its byte cap. A copy from a Guacamole session or a direct web-IDE iframe is not controlled by this policy.

At Locked (L2) and Enhanced (L3), the contained reviewer session uses the same sidecar. Output checkers use it to inspect staged content, and it is the only interactive session at those levels. Paste-in is also blocked in that session.

### Limits

- Only channels covered by deployment evidence can be counted as controlled. Clipboard and file-transfer controls do not control pixels. Screenshots, screen recording, photographs, retyping and on-device text recognition remain possible.  
- Paste-in follows the space clipboard policy; a `limit` mode is bounded by the space cap or the deployment-wide per-operation cap. Copy-out on browser-owned Guacamole and web-IDE channels is not controlled.  
- Streaming adds latency to interactive work \- the trade-off for security.  
- An application that cannot run behind the sidecar is not offered in Controlled. An exception applies only when it is recorded on the verdict page.

## Evidence you can expect

Each deployment produces the evidence below. Every item has a stated scope, date and owner in the deployment documents.

> **Status: [PARTIAL] — evidence.** The in-product pack contains the SATRE
> assessment and the Five Safes index. The full decision receipt is
> requester-only; a tenant auditor or manager receives the tenant projection
> (decider, time, reason and reviewed or manifest fingerprint, without the
> recipient email), and a foreign caller gets 404. Auditors read the
> owner-approval `request_fingerprint`, the `manifest_sha256` and the bounded
> decision note on the `export.request` row. The other documented pack items
> are separate surfaces with a named carrier and gap. Event classes with no
> writer are listed in the audit page's class-coverage statement. Reads are
> per organisation (`tenant_scope`).

| Evidence                     | What it shows                                                                                                     | Limit                                                                                                                                                           |
| :--------------------------- | :---------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Audit trail                  | Who acted, when, and in which project, including refusals and failed actions                                      | Tamper-evident, not tamper-proof                                                                                                                                |
| Chain status                 | A statement that the audit trail's chain is verified through a stated date, and the date from which records exist | Records start when capture starts; earlier history is not reconstructed                                                                                         |
| Control records              | A fixed record shape for access, level changes, export decisions, and machine and agent actions                   | Completeness is claimed per control; a control with no writer is listed as a gap                                                                                |
| Decision receipts            | For each released or refused output: the decider, time, reason and fingerprint of what was reviewed               | The receipt artifact is requester-only. A tenant auditor or manager reads the tenant projection: decider, time, reason and the reviewed or manifest fingerprint, without recipient email. Auditors read the owner-approval fingerprint, `manifest_sha256` and the decision note on the `export.request` row |
| Governance decision records  | Agreement versions, approvals, refusals, expiries, and the recorded roles that decided                            | Records what people decided; does not create legal authority                                                                                                    |
| Roster and key-custody views | Who has access, why (explicit, derived, automatic or approval), at which level, and which keys they hold | Accuracy depends on the recorded grant data; unverifiable sources are marked unknown, not guessed. The view includes organisation-derived rows or an explicit count-and-escalation, and a residual projection of sessions, credentials and pending grants. It is not proof that access ended |
| Verdict page                 | One state per control: enforced, not enforced, not proven or not applicable                                       | Missing evidence shows as not proven; old evidence shows as stale                                                                                               |
| Key-custody map              | For each storage type: covered bytes, key holder, rotation, subprocessor, region and last verification            | Unresolved custody is shown as unresolved                                                                                                                       |
| Subprocessor register        | Each vendor, its purpose, data classes, region and a named owner                                                  | Unrecorded entries are marked; confirm completeness before relying on it                                                                                        |
| Deletion record              | What was removed on each data plane, what remains, and until when                                                 | Reported per plane; no complete-erasure claim while a residual copy exists                                                                                      |
| SATRE self-assessment pack   | A versioned assessment of one operated environment, with dated evidence for each filled cell                      | A self-assessment, not a certification                                                                                                                          |

### Limits

- Nuvolos does not backfill history that was never recorded.  
- Nuvolos shows a missing control as not proven, never as met.

## Evidence pack contents

The documented evidence pack has nine items. In this deployment the pack read embeds the SATRE assessment and the Five Safes index; the other eight are separate surfaces with a named carrier and an explicit gap. Every document states its scope, version and date.

| Item                             | Contents                                                                      | Format                                                  | Refresh cadence                               |
| :------------------------------- | :---------------------------------------------------------------------------- | :------------------------------------------------------ | :-------------------------------------------- |
| SATRE self-assessment pack       | Scores, pinned specification version, dated evidence per filled cell          | Versioned document; per deployment                      | Per assessment                                |
| Key-custody map                  | Covered bytes, key holder, rotation, subprocessor, region, last-verified date | Generated from one source and checked for drift         | Per entry; cadence per deployment             |
| Subprocessor register            | Vendor, purpose, data classes, region, named owner                            | Per deployment                                          | Per deployment                                |
| Governance decision records      | Agreement versions, approvals, refusals, expiries, deciding roles             | Per deployment                                          | Per decision                                  |
| Decision receipts                | Decider, time, reason, fingerprint of the content reviewed                    | Recorded; unsigned                                      | Per decision                                  |
| Audit trail export               | Trail entries with the chain head, and the chain status statement             | Encrypted, with a documented decryption procedure       | Scheduled per deployment; or pulled on demand |
| Roster and effective-access view | Who can reach the project, each dataset and instance, and why                 | Per deployment                                          | Per deployment                                |
| Verdict page                     | One state per control; stale evidence marked                                  | Derived from the evidence the enforcement decision uses | Per deployment                                |
| Deletion record                  | Per data plane: deleted, retained, or residual until a stated point           | Per deployment                                          | Per close-out                                 |

**Deployed pack.** The in-product pack marks SATRE `provided`. The nine-item index marks the other eight items `not_provided` with a named carrier and gap: key-custody map and subprocessor register are deployment documents; governance decisions are read from the organisation audit trail; receipts are request-scoped at the receipt route; the audit export is prepared on demand; the roster is space-scoped; the verdict is read at its own route; and the deletion record is read from the close-out dispositions and audit trail. The Five Safes index is included with the assessment.

&nbsp;

### Limits

- The pack reports evidence. The organisation reviews it and decides what assurance to accept.  
- A scheduled export shows the latest deliveries (default 30) and their outcomes. A failed delivery raises an alert and does not mean the file arrived. The readiness payload does not expose a separate last-successful timestamp.

## Audit trail

The audit trail records each governed action, refusal and failure as an entry in an append-only sequence. Each entry names the real actor, the subject, the scope, the before and after state, the decision and reason, and the outcome. A failed or partial action is never recorded as a success. A retry is a separate entry.

No audit field holds a bearer token, invitation or delivery link, password, API key, session secret or sensitive data content. A field may reference a link identifier, but never the link itself.

Tenant administrators and auditors read the records in their own tenant. A tenant is the deployment-defined scope; this deployment records one organisation as the tenant (`tenant_scope`). A dedicated TRE `AUDITOR`/`GUARDIAN` role and a full tenant audit viewer are available in this release: organisation managers, auditors and guardians read the organisation trail, and a space audit slice is also available. Reads are per organisation and never a cross-tenant union; no route accepts a tenant identifier.

Platform operators (Nuvolos or the operator the deployment agreement designates) use a separate operator-only platform trail. It is not the tenant view. A sysadmin may read one named organisation's tenant trail under the operator scope; that read is written to that organisation's trail and is not a cross-tenant union. Operators cannot edit or delete audit records.

### Audit record fields

| Field               | Meaning                                                                                                                  |
| :------------------ | :----------------------------------------------------------------------------------------------------------------------- |
| Time of event       | The actual time of the event, in UTC. Not the time of a later summary or export                                          |
| Real actor          | The person, service or agent that triggered the action                                                                   |
| Acting for          | The identity the action ran under, when an approved delegation or impersonation applied. Blank when it matches the actor |
| Actor type          | Person, service or agent. Machine and agent actions are attributable, never anonymous                                    |
| Surface             | The route that carried the action: user interface (UI), programming interface (API), command line or scheduled task      |
| Subject             | A typed reference to the project, space, instance, dataset, request or person                                            |
| Scope               | The role, dataset version, recipient or data plane that the event covers                                                 |
| Before and after    | The previous and new state for role and policy changes. The previous state is never overwritten                          |
| Decision and reason | Approve, return for changes or reject, with a reason code and text. Refusals carry reasons too                           |
| Outcome             | Applied, refused, failed or pending                                                                                      |
| Request reference   | Groups all events that belong to one process                                                                             |

Separation-of-duty checks test the real actor. They also test the identity the action ran under.

The audit UI stores `allow`/`deny`/`error` and `human`/`service`/`agent`; it maps them for display to the legal outcomes and exposes a structured before/after, scope and decision projection. A `pending` outcome is not stored today; it is shown as `pending` only where the process record carries it.

### Event classes covered

Break-glass is the governed route for operator access to protected data. It is defined in this table and applies in the roles section below.

| Event class                     | Examples                                                             | What is recorded                                              |
| :------------------------------ | :------------------------------------------------------------------- | :------------------------------------------------------------ |
| Authentication                  | Sign-in to the platform                                              | No TRE writer; sign-in is federated to the identity provider and observed only as a verified token |
| Access-control changes          | Role grants, role changes, revocations                               | Before and after state, scope, origin                         |
| Data access and egress          | Access to a dataset or instance, export and delivery events          | Export, delivery, pull and evidence reads are written; dataset/instance open has no writer yet |
| Invitations and requests        | Sent, accepted, revoked, withdrawn                                   | Subject, role, outcome                                        |
| Governance assignments          | Nomination, acceptance, revocation, expiry                           | Written from this release; earlier events were not captured   |
| Decisions                       | Approve, return for changes, reject                                  | Decision, reason, the exact version decided                   |
| Refusals and failures           | Refused attempts, including self-approval; failed or partial actions | Reason; the attempt stays on the record                       |
| Level and enforcement changes   | Level changes, a control switched off, a bypass added or removed     | Before and after state, owner, expiry                         |
| Clipboard and transfer attempts | Copy-out and paste-in on covered Controlled-session channels         | Direction, size, outcome (allow or deny); never the content   |
| Break-glass actions             | Operator access to protected data                                    | Ticket, second approver, scope, expiry, notification, outcome |
| Agent and machine actions       | Submissions, refusals and state changes                              | Agent identity, run, sponsor                                  |
| Agreement changes               | New versions, signatory entries, expiries                            | Written from this release; earlier changes were not captured  |
| Deletion and close-out          | Per-plane disposition                                                | Plane rows, residual window and executor; written from this release |
| Pauses                          | Stop controls on automated work                                      | Principal (the paused agent identity), scope, actor           |

Coverage is published per class. The audit page's class-coverage statement records: authentication has no writer (federated sign-in); data access and egress is capture-start, with dataset/instance open still a gap; clipboard transfer, agreement change, deletion/close-out and governance-assignment writers exist from this release, so earlier events in those classes are not reconstructable. The remaining classes are written. A missing row in a no-writer class means "not recorded", not "did not happen".

### Export and off-platform delivery

The organisation can hold the trail outside Nuvolos. A scheduled, encrypted export carries the trail with the chain head. The organisation can also pull records through a cursor-based interface. A failed delivery raises an alert, which does not confirm that the file arrived. The organisation receives a documented procedure to decrypt and verify what it gets. The trail can also feed the organisation's own security information and event management system.

### Honest properties

- **Tamper-evident.** Records are chained by an unkeyed digest. Someone who can rewrite rows and recompute the chain can defeat it. Single-row tampering is detectable.  
- **Starts when capture starts.** The trail cannot reconstruct earlier history.  
- **Retention per record class.** The deployment states how long each class of record is kept.  
- **Unsigned.** Receipts and entries are not signed.  
- **Completeness per event class.** Where a control has no writer, the gap is listed.

### Limits

- Nuvolos does not describe the trail as tamper-proof or immutable.  
- Nuvolos does not claim operator blindness. Operator access is accountable and time-limited.

## Lifecycle and request states

Each governed process has one current-state record. That record says where the process is now, who holds the next action, and what it waits for. The audit trail holds the history of the same process.

### Project lifecycle

| State                | Meaning                                                                                              | Next states                                                                               | Gate to move on                       | Protected work                                       |
| :------------------- | :--------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------- | :------------------------------------ | :--------------------------------------------------- |
| Draft or requested   | Purpose, people, data, level and budget are described                                                | Awaiting decisions; Refused or withdrawn                                                  | None to submit                        | None; no sensitive data                              |
| Awaiting decisions   | Agreement, data approvals, legal review where required, and readiness are outstanding                | Active; Refused or withdrawn                                                              | Project creation and activation gate  | None                                                 |
| Active               | All required decisions are present and valid, the environment is ready, and grants are issued        | Suspended; Close-out requested                                                            | Each action still passes its own gate | Yes, inside approved scope                           |
| Suspended            | A condition failed: agreement expired or withdrawn, access review failed, incident, or resource stop | Active, once the failed condition clears and a valid decision exists; Close-out requested | Required decisions valid again        | No new protected work                                |
| Close-out requested  | The project is ending; outputs are resolved; disposition is agreed                                   | Closed                                                                                    | Deletion and close-out gate           | Winding down; releases still pass the output airlock |
| Closed               | Access revoked; per-plane disposition and residual windows recorded                                  | None (end state)                                                                          | Deletion and close-out gate passed    | None                                                 |
| Refused or withdrawn | The decision was no, or the requester withdrew                                                       | None (end state)                                                                          | Not applicable                        | None; reasons and evidence kept                      |

**Enforced state gate.** Protected entry points refuse work in Draft or requested, Awaiting decisions, Suspended and Closed; Refused or withdrawn is a terminal record. Activation requires a purpose, a live project owner, an effective agreement version and the recorded dataset and readiness decisions, and it is approved by an independent project approver: a live `PROJECT_OWNER` who is not the requester, or an `ORG_OVERSIGHT` holder/organisation manager. Legal and ethics checkpoints are recorded only where the deployment policy enables them; they are external references, not an in-product legal engine.

The project record stores purpose, state, agreement reference, owners/managers, timestamps, and the approval snapshot captured at activation (protection level, dataset references, live roster and resource envelope). Live level, dataset and roster records remain separate; the snapshot is the state that was approved.

### Request states

Access, import, export, transfer and deletion requests share one state grammar.

| State                  | Meaning                                                                                       | Next states                                            | Gate to move on                                                                                               |
| :--------------------- | :-------------------------------------------------------------------------------------------- | :----------------------------------------------------- | :------------------------------------------------------------------------------------------------------------ |
| Submitted              | Request recorded with requester, scope and reason                                             | Checks running; Cancelled or withdrawn                 | Intake only; submission grants nothing                                                                        |
| Checks running         | Required checks run where the request type has them; every outcome is recorded, including failed and not performed            | Awaiting decisions; Held; Rejected                     | Required checks pass where configured. An import has no check engine in this release: it records `checks_state=not_performed` and the custody decision proceeds without a check result |
| Awaiting decisions     | Required human decisions are outstanding                                                      | Decided; Expired or superseded; Cancelled or withdrawn | Required decisions are present, in scope and valid                                                            |
| Decided                | Approve, return for changes or reject, with reasons                                           | Effective or delivered; Submitted again; Closed        | The approval binds to one scope and version where the request has one                                         |
| Effective or delivered | The action happened: access granted, import decision recorded, output retrieved, or deletion executed | Revoked; Expired or superseded                         | Delivery goes only to the named recipient                                                                     |
| Revoked                | An authorised actor ended a grant or approval early                                           | None for that grant                                    | New dependent work is refused                                                                                 |
| Failed or partial      | The attempt ran but did not achieve its effect                                                | Retried as a new attempt                               | Nothing counts as complete                                                                                    |
| Cancelled or withdrawn | The requester or an administrator stopped the request                                         | A new request may be filed                             | The effect must be observed                                                                                   |
| Expired or superseded  | Validity or applicability ended before use                                                    | A new request is required                              | The gate blocks until a new decision exists                                                                   |

### Close-out dispositions

Close-out uses eight data planes: `instance_files`, `tables`, `bulk_storage`, `snapshots`, `backups`, `external_store`, `logs` and `staging`. Each plane has one structured disposition row: `deleted`, `archived`, `retained` or `not_present`. A `retained` or `archived` row carries `residual_until`; `external_store` names the external copy unless the disposition is `not_present`. A free-text declaration is only a note, not the record.

Approval requires a valid row for all eight planes and is refused while any is missing. Execution runs `requested → approved → executing → executed` (or `failed`), records one check per observation, revokes access, stops observed sessions and runs, and sets the project `Closed` only when every check passes. The approver must be independent of the requester; the executor cannot be the close-out decider, and the delete actor cannot be the close-out decider. Deletion copy says the data is deleted from the platform with residual or provider copies until their documented expiry; it never says "permanent".

### Limits

- A transition is not complete until the authoritative record holds it.  
- A queue, a dashboard strip or a wait-time statistic measures progress. It is not a legal record.  
- A disagreement between the current-state record and the audit trail is a defect. The deployment reconciles it and raises an alert.

## Governance gates

A gate lets a protected action proceed only when the required decisions are present, valid and in scope. Seven gates apply.

| Gate                                         | Decisions required                                                                                                                                 | Notes                                                                                                                                                                                                                                                                         |
| :------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Project creation and activation              | Purpose, live project owner accountability, effective agreement, dataset approvals, readiness evidence, and legal/ethics checkpoints only where deployment policy enables them | Approved by an independent project approver: a live `PROJECT_OWNER` who is not the requester, or an `ORG_OVERSIGHT` holder/organisation manager. Protected work does not start until these are present |
| Access grant                                 | Project approval for the person, dataset approval, and any training or eligibility condition                                                       | An invitation is not a grant                                                                                                                                                                                                                                                  |
| Import                                       | Custodian decision over the referenced existing platform snapshot; controller or asset-owner conditions                                            | No check engine runs in this release. Approval records the decision and binds one decision-only dataset-version record; it publishes no dataset and exposes no read-only mount. External upload, URL fetch and object-store attach are refused |
| Export and release                           | Disclosure review by the required independent checkers; release authority of the data owner or delegate; delivery to a named recipient             | A missing checker holds the request. A missing advisory check goes to a person and is not a pass                                                                                                                                                                              |
| Cross-project or cross-organisation transfer | Cross-space transfer into a Controlled destination is refused in this release                                                                    | The refusal is the enforced boundary; a same-space copy does not cross a boundary                                                                                                                                                                                             |
| Deletion and close-out                       | A structured disposition row for each of the eight planes; independent approval; custodian/operator execution; legal or retention review where policy requires | Never claims complete erasure while a copy remains; the executor cannot be the close-out decider                                                                                                                                                                              |
| Configuration change                         | A change to gate policy, protection level or approval requirements                                                                                 | Recorded. A change cannot weaken minimum controls or lower a level in place. A tier raise is refused unless the project is active and the standing-export preflight passes                                                                                                     |
| Resource change                              | No approval gate covers resource creation, mapping or size enablement                                                                              | Account-level `hpc_enabled` and the space pay-as-you-go toggle are the only enablement controls; there is no per-space record of individual sizes or GPU pools. A per-subtree node-pool disable is enforced at start and in the size list. Not counted among the seven gates |

The gate rules are:

- **Empty means blocked.** If a gate needs a reviewer or approver and none is assigned, the action holds with a visible reason. Nuvolos never approves for lack of an approver.  
- **No self-approval.** A requester never approves their own request, grants their own access, or approves their own import or export. Neither the requester nor the executor of a governed action approves it.  
- **Agents never decide.** Agents and machine identities never approve, check, release or sign.  
- **Humans decide; checks assist.** Automated disclosure checks inform a person. They do not approve.  
- **Decisions carry scope.** A decision names its project, dataset version, recipient and data plane. Scope and validity are checked when the gate is used.  
- **One vocabulary.** The three outcomes are approve, return for changes and reject. The requester can also withdraw.  
- **Enforced means enforced.** Warning-mode controls, log-only rules and policy text do not stop an action. A deployment states which gates are enforced, which only observe, and which are not in place.

**Deployed authority.** A tier raise is decided only for an `active` project, by the project approver or a `WORKSPACE_LIFECYCLE` holder, after the standing-export preflight passes; the `tier_raise`, `tier_reattestation` and `tier_security` decision set is enforced. Legal and ethics checkpoints are recorded only where deployment policy enables them; they are external references, not an in-product legal engine. The approval records its basis (`project_owner`, `recorded_assignment` or the legacy organisation-manager substitution).

### Import intake sequence

> **Status: [NOT IN THIS RELEASE] — import intake.** This deployment records an
> import request as an evidence-only custody decision over an existing, live,
> non-development platform snapshot. It does not quarantine or copy bytes, run
> or gate checks, execute intake, publish a dataset or expose a read-only mount.
> External upload, URL fetch and object-store attach are refused. Approval
> records the decision and binds one decision-only dataset-version record to
> the snapshot and request digest; that record is not a publication or a mount.
> These are target-design capabilities.

1. **Request.** A project member states what comes in, which existing platform snapshot it references, why, and the intended use.  
2. **Evidence record.** The request references an existing, live, non-development platform snapshot. No bytes are quarantined or copied.  
3. **Declared checks.** The request carries one declared-checks list with `checks_state=not_performed`; no check runs or gates the decision.  
4. **Custodian decision.** An authorised custodian approves, returns for changes or rejects with reasons. The requester or executor cannot approve their own action. No agent can decide.  
5. **Decision only.** Approval records the decision and binds one decision-only dataset-version record; it publishes no dataset and exposes no read-only mount. Publication is a target-design capability.

### Release sequence

> **Status: [PARTIAL] — output airlock.** This release enforces a frozen
> selected-item manifest with checksums, a data-owner source approval bound to
> the request fingerprint, one assigned checker decision, and single-use
> expiring delivery. It does not enforce a staging-area census (the manifest is
> the requester's selection), a separate L1 release-delegation grant, a
> contained reviewer session, or L2/L3 dual control. A coverage gap is not
> releasable. The delivery link must authenticate the named recipient.

The `l2_l3` key records the target-state status; the delivered output controls are stated here.

1. **Refusal and redirect.** An ordinary export route refuses with a reason. The refusal opens a submission prefilled with the refused items.  
2. **Staging.** The requester places the exact output set in the project's staging area.  
3. **Frozen manifest.** The request binds to a frozen manifest that lists the exact items the requester selected, each with a checksum. The manifest is the requester's selection, not a census of the staging area; anything staged but not listed is a coverage gap for human review.  
4. **Advisory check.** Checks produce a report against the manifest. A missing report is labelled check not performed. It is never a pass.  
5. **Human review.** Checkers see the frozen manifest, the check results and a comparison with the latest prior release. At Controlled (L1), the output checker uses an ordinary platform identity, views material inside the project, and can read a read-only view of the frozen hashed content (`checker_content` is available). A contained reviewer session at Locked (L2) or Enhanced (L3) is *target model (not in this release)*: direct download and export would be blocked, while screenshots and retyping remain possible.  
6. **Decision.** The checker approves, returns for changes or rejects. Overdue requests escalate or expire. They never release automatically.  
7. **Release authority.** Release is a separate authority act. The data owner whose approval matches the request fingerprint, or an effective `RELEASE_AUTHORITY` holder, mints the recipient-bound link after the checker's disclosure decision and the source approval. No separate L1 release-delegation grant exists in this release. The requester never releases, and a checker's approval does not release content on its own.  
8. **Delivery.** Approved content goes to the authorised recipient through an identity-bound, expiring, single-use link. An interrupted transfer is recorded as not complete.  
9. **Revision.** Any change to the bytes invalidates the manifest and the approval. The new content is manifested and reviewed again.

### Limits

- Nuvolos does not promise a turnaround time for any gate. Waits are measured and shown.  
- Nuvolos does not require legal review for every gate. The organisation's policy decides.  
- A recorded approval shows who decided and when. It does not show that processing is lawful.  
- A retrieval record does not prove that the recipient deleted later copies.  
- Nuvolos does not promise automated detection of differencing risk across several releases. The human decision covers it.  
- Trained model artefacts do not leave by default. The project policy, set before training begins, decides whether they may.  
- An output that cannot be meaningfully inspected stays inside the project unless the project policy permits its release.

## Agreements and signatories

**What this deployment records.** The platform stores one non-empty `agreement_reference` per project and an append-only `tre_agreement_version` row: reference, version label, status (`draft`, `signed`, `effective`, `superseded`, `expired` or `terminated`), signatory name, capacity and evidence reference, recorded-by and time, and effective, expiry and superseded dates. Approval promotes the matching signed or effective row and supersedes the prior effective row. An edit on a submitted or active project reopens review, keeps the old version and creates a new signed row; clearing an active agreement is refused. Parties, scope, conditions and legal sufficiency are not recorded or enforced; the signed document stays outside the platform.

| Field               | What is recorded                                                                             |
| :------------------ | :------------------------------------------------------------------------------------------- |
| Reference and version | The `agreement_reference` and an optional version label                                    |
| Status              | Draft, signed, effective, superseded, expired or terminated                                  |
| Signatory           | Named person, declared capacity and an evidence reference. The reference is recorded, not verified |
| Dates               | Recorded at, effective at, expires at and superseded at                                      |
| Recorder            | The person and time that recorded the row                                                    |
| Not recorded        | Parties, scope, conditions, permitted outputs and legal sufficiency                          |

Agreement lifecycle

| State      | Meaning                                                       | Next states                     | Effect on gates                                                |
| :--------- | :------------------------------------------------------------ | :------------------------------ | :------------------------------------------------------------- |
| Draft      | Terms and parties are drafted; not signed                     | Signed; Terminated              | No gate can rely on it                                         |
| Signed     | Signatory, capacity, date and document reference are recorded | Effective; Terminated           | Not in force; gates do not rely on it                          |
| Effective  | In force from its effective date until expiry                 | Superseded; Expired; Terminated | Gates rely on its scope and conditions                         |
| Superseded | Replaced by a later version; kept in the record               | None                            | Approvals bound to it follow the material-change rule          |
| Expired    | The term has ended                                            | Superseded by a renewed version | Dependent gates block actions that lack valid authority        |
| Terminated | Ended before its expiry                                       | None                            | Dependent gates block; existing access is suspended per policy |

A change to the recorded agreement on a submitted or active project reopens review and requires a new approval; the prior version is retained and the change is audited with the old and new version. The platform does not distinguish a non-material correction and does not extend an approval automatically.

A project owner who signs as an authorised signatory does not approve their own access or export. Any later request still needs an independent approver.

### Limits

- Nuvolos records who signed and under what claimed authority. It does not verify that the signatory could bind the organisation, and it records the evidence reference rather than checking it.  
- Nuvolos provides no digital-signature service and no qualified signatures.  
- Nuvolos does not decide whether a document is legally sufficient. A chat message or verbal review is not a decision record.  
- Signing outside Nuvolos is recorded by an authorised person, with the document reference, before the gate activates.

## Roles and separation of duties

Platform roles and governance assignments are separate. A platform role says what the software allows. A governance assignment says who is accountable for a decision.

Three rules apply throughout:

- **A name is not an authority.** Creator and owner labels and administrator roles are metadata. They are not legal roles.  
- **Legal and controller roles come from the organisation.** Nuvolos records a nomination and its scope. It does not confer the role.  
- **Combined roles follow the stricter rule.** Where one person holds two roles, the stricter rule applies to each sensitive action.

> **Status: [PARTIAL] — governance roles.** Platform roles (`AUDITOR`,
> `GUARDIAN`, `DATA_OWNER`, `CUSTODIAN`, `PROJECT_OWNER`, `PROJECT_MANAGER`)
> record active and revoked state. Time-bounded governance assignments record
> `DPO`, `LEGAL_REVIEWER` and `ORG_OVERSIGHT` with duty, scope, nominator,
> start/end, identity-bound acceptance, status, revocation and bounded advice.
> A DPO or legal-reviewer assignment grants metadata-only read, never data
> access; an `ORG_OVERSIGHT` assignment grants oversight authority, not data
> access. A `GUARDIAN` is a platform read/review role, not the DPO. Recusal
> state, DPIA records and an in-product legal decision engine remain outside
> this release.

### Duties

| Duty                                                             | What it decides                                                                         | Boundary                                                                                                                                                                                                            |
| :--------------------------------------------------------------- | :-------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Data controller                                                  | Whether a project may access a dataset, and on what terms                               | Designated by the organisation; not a platform role                                                                                                                                                                 |
| Information asset owner                                          | Dataset conditions, permitted uses and outputs                                          | Authority comes from the organisation's agreements. The asset owner, data owner and data provider may be one party or several. Release authority follows the agreement and recorded delegations                     |
| Data custodian                                                   | Import custody decisions and dataset-access operation under the data controller's or asset owner's instructions | No intake, quarantine, publication or mount runs in this release. Administration alone is not data-use authority |
| Project owner                                                    | Purpose, terms, owner accountability, and nomination of the project manager | May approve another person's project submission while live and independent; signs for the organisation only with separately granted authority                                                                       |
| Project manager                                                  | Membership and lifecycle actions with `MEMBERSHIP_ADMIN`/`WORKSPACE_LIFECYCLE` at the exact space, or as organisation manager | A `PROJECT_MANAGER` role alone cannot invite or change roles. Cannot approve their own request or widen their own scope |
| Legal reviewer                                                   | Records the legal checkpoint where deployment policy requires it                        | A time-bounded `LEGAL_REVIEWER` governance assignment with nominator, scope, start/end, identity-bound acceptance, status, revocation and bounded advice; metadata-only read and no data access. Legal-condition review is enforced only where policy requires it (default off). Is not an output checker; recusal recording is target-state |
| Data protection officer                                         | Advice and oversight within the organisation's mandate                                  | A time-bounded `DPO` governance assignment; the bounded `advice` field is the recorded advice, with nominator, scope, start/end, acceptance, status and revocation. No position engine; does not approve actions and gains no data access |
| Checker                                                          | Disclosure review of staged output                                                      | Never the requester, the agent's sponsor, or any agent                                                                                                                                                              |
| Delegate                                                         | The specific authority delegated, and nothing wider                                     | A named human, not the requester, with recorded scope and dates                                                                                                                                                     |
| Infrastructure operator (the party that runs the infrastructure) | Environment provisioning, capacity and unsupported changes                              | Only as the deployment agreement assigns; not a data-access authority                                                                                                                                               |

A governance assignment, for `DPO`, `LEGAL_REVIEWER` or `ORG_OVERSIGHT`, is nominated by an organisation manager or sysadmin and activated only by the named holder, identity-bound. It records duty, scope (deployment-wide, a space, or project ids), nominator, start and end, acceptance, status, revocation and bounded advice. Acceptance grants only the metadata-read or oversight capability for that duty, never data access.

Project and tier approval accept a live `PROJECT_OWNER` who is not the requester, an `ORG_OVERSIGHT` holder/organisation manager, or, for a tier raise only, a `WORKSPACE_LIFECYCLE` holder. Close-out execution requires `CLOSEOUT_EXECUTOR`, and that executor cannot be the decider. Ethics, DPIA and recusal records remain outside the platform.

### Separation-of-duties matrix

The matrix summarises the rules in this section.

| Role                    | Can request                                                       | Can approve                                                                                        | Cannot                                                                                                                 |
| :---------------------- | :---------------------------------------------------------------- | :------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------- |
| Requester               | Create and submit requests; respond to a return for changes       | Nothing on their own request                                                                       | Approve their own request; check their own output; receive output unless separately authorised                         |
| Project owner           | Propose purpose, datasets and terms; nominate the project manager | Another person's project submission; its own owner-accountability decision; the manager nomination | Approve their own access or export; approve their own submission; sign for the organisation without separate authority |
| Project manager         | Membership and lifecycle actions with `MEMBERSHIP_ADMIN`/`WORKSPACE_LIFECYCLE` at the exact space, or as organisation manager | Role changes within that delegated scope, once required approvals exist                            | Approve their own request; widen their own scope; approve their own import or export; invite or change roles from `PROJECT_MANAGER` alone |
| Space administrator     | Create and delete instances; invite users at L0                   | Space configuration within scope                                                                   | Approve their own governed request. At Controlled (L1) and above, administration derives no editor role or data access |
| Organisation oversight holder | Nothing on requests                                          | Project approval, tier decisions and close-out approval within the assigned organisation and scope | Act outside the assigned scope; approve their own request                                                              |
| Agent sponsor           | Create, scope and revoke an agent                                 | Nothing on the agent's output                                                                      | Act as the agent's checker                                                                                             |
| Data controller         | Designate the project's data arrangements                         | Whether a project may access a dataset, and on what terms                                          | Be created by a platform role                                                                                          |
| Data custodian          | Submit an import request                                          | Decide an import and bind one decision-only dataset-version record                                | Decide their own request; approve on an agent's authority                                                              |
| Data owner or delegate  | Set release conditions for outputs                                | Release authority over output, for a named recipient                                               | Decide their own request, as a delegate                                                                                |
| Checker                 | Nothing on requests                                               | Disclosure decision on staged output                                                               | Be the requester, the agent sponsor, the run principal or any machine identity; release without independent delegation |
| Legal reviewer          | Nothing on requests                                               | Record the legal checkpoint where deployment policy requires it                                    | Approve the project; decide their own request; read data beyond agreement/request metadata; act where conflict rules bar them |
| Data protection officer | Nothing on requests                                               | Record bounded advice in the assignment's `advice` field                                          | Approve any action; gain data access; substitute for a legal reviewer                                                  |
| Auditor                 | Nothing on requests                                               | Nothing                                                                                            | Edit records; read beyond the authorised scope                                                                         |
| Recipient               | Nothing                                                           | Nothing                                                                                            | Pass a released link to anyone else                                                                                    |
| Agent                   | Submit output, and import requests where policy allows            | Nothing                                                                                            | Approve, check, promote, sign, release or act as custodian                                                             |
| Operator                | Request break-glass access                                        | Pause automated work; a second approval on another person's break-glass request                    | Edit or delete audit records; reach protected data outside break-glass                                                 |

Where one person holds several roles, the matrix applies to each role they hold.

### Operator access and break-glass

Break-glass is the only route for operator access to protected data. **Status: [PARTIAL] — break-glass.** Scope is one named tenant connection; the operator impersonates that connection for the grant lifetime and inherits everything the target can reach. A ticket, a second approver who is not the requester, an expiry and the target connection are recorded. The designated tenant contact is notified first; recorded tenant managers and live `GUARDIAN` holders are a best-effort fallback, and a `partial` or `failed` delivery outcome is recorded on the append-only `break_glass.notification` row. A tenant acknowledgement or contest is an append-only review row; a contest alerts support and does not revoke access. The state machine is `requested`, `approved`, `denied`, `revoked`; there is no requester withdrawal or return for changes. Enhanced (L3) dual-authorised access is *target model (not in this release)*.

### Effective access

The effective-access view shows recorded role and instance grants, their origin (explicit, derived, automatic, approval or unknown), and the grant window with an expiry state. The `approval` origin and grant expiry are present in this release. Application sessions, credentials and pending grants are a separate residual projection; the roster is not proof that access ended. Incomplete or unverifiable sources are marked as unknown, not guessed.

### Limits

- At Open (L0), a space administrator inherits editor rights on every instance, including read access to snapshots. At Controlled (L1) and above, TRE levels do not derive editor access from administration alone, and the ordinary space-admin row is not a TRE data-access grant.  
- Auto-assignment creates roster rows from organisation role and space visibility. Each row shows its origin. Derived access is access, not approval.  
- Revoking an organisation role does not remove the space or instance roles that auto-assignment created earlier. At Controlled (L1), explicit role discovery is performed on revoke and itemized decisions need to be made.  
- Whether a tenant administrator can read project content depends on effective access. The deployment must evidence it.

## Worked audit trace: one project from request to close-out

This example follows one Controlled project from request to close-out. It uses generic roles. Times are relative to the project's start. It shows the target flow. The platform records project, governance-assignment, role, agreement, airlock and close-out rows; legal-reviewer, DPO, ethics and retention records that a deployment keeps outside the platform remain external. Steps that depend on L2/L3 are target-state.

| Day and time  | Event                                                                                               | Actor role                           | Record type                      | Outcome                                                          |
| :------------ | :-------------------------------------------------------------------------------------------------- | :----------------------------------- | :------------------------------- | :--------------------------------------------------------------- |
| Day 1, 09:00  | The project owner nominates a project manager                                                       | Project owner                        | Governance assignment            | Pending                                                          |
| Day 1, 10:30  | An independent legal reviewer records approval of the nomination, where policy requires it          | Legal reviewer                       | Decision record                  | Approved                                                         |
| Day 1, 11:00  | The project manager accepts the nomination                                                          | Project manager                      | Governance assignment            | Applied                                                          |
| Day 2, 09:00  | A signatory records the data-access agreement, with its document reference                          | Organisation signatory               | Agreement record                 | Signed; effective from its effective date                        |
| Day 2, 14:00  | A custodian who is not the requester approves the custody decision, under the data owner's agreement | Data custodian                       | Decision record; dataset version | Decision-only dataset-version record bound to the request; no publication or mount |
| Day 3, 09:00  | The project manager invites a researcher; the researcher accepts at 10:00                           | Project manager (with membership capability); researcher | Audit event                      | Invitation pending until accepted; then applied, origin explicit |
| Day 3, 10:05  | The project manager tries to approve their own access request                                       | Project manager                      | Audit event                      | Refused, self-approval                                           |
| Day 4, 16:00  | The researcher stages an output set and submits it with a frozen manifest                           | Researcher                           | Export request; lifecycle record | Submitted                                                        |
| Day 4, 16:01  | The advisory check runs; one staged file is not on the manifest                                     | Automated check                      | Audit event                      | Coverage gap sent to human review                                |
| Day 5, 09:00  | The checker approves the exact frozen content                                                       | Checker                              | Decision record                  | Approved                                                         |
| Day 5, 09:30  | The data owner authorises release to the named recipient, and a single-use link is issued           | Data owner                           | Decision record; delivery record | Delivered                                                        |
| Day 20, 10:00 | The periodic access review confirms the roster                                                      | Project manager, with the data owner | Audit event                      | Confirmed                                                        |
| Day 40, 10:00 | Close-out is requested, and outputs are resolved                                                    | Project owner                        | Lifecycle record                 | Close-out requested                                              |
| Day 41, 09:00 | Access is revoked, per-plane dispositions are executed, and one backup keeps a residual window | Close-out approver; executor      | Deletion record                  | Closed, with a residual until the backup's expiry                |
| Day 41, 09:30 | The project record closes; the audit trail stays for its retention window                           | Project owner                        | Lifecycle record                 | Closed                                                           |

The audit trail keeps every row. The lifecycle record keeps only the current state, which is closed at the end. Roles and timings vary by deployment.

## SATRE self-assessment

SATRE is a self-assessment specification for an operated research environment. A Nuvolos assessment covers one named deployment, or a named deployment class with per-deployment supplementary evidence; the shipped assessment is the Controlled (L1) baseline. It complements standards such as ISO/IEC 27001\.

SATRE groups its requirements into four core pillars: Information Governance; Computing Technology and Information Security; Data Management; and Supporting Capabilities. An optional fifth pillar covers federated research environments.

### How scoring works

1. Each requirement carries an importance: Mandatory, Recommended or Optional.  
2. Each requirement scores 0 (not met), 1 (sufficient), 2 (satisfied) or N/A.  
3. A capability is met when all its Mandatory requirements score 1 or 2\. A pillar is met when all its capabilities are met.  
4. Nuvolos reports a versioned, evidence-linked evaluation. It does not report a percentage or a badge.  
5. Each filled cell links to dated evidence. A control that cannot be shown with dated evidence scores as a gap.

**Example.** A capability holds one Mandatory requirement scored 0\. That capability is not met, and neither is its pillar. Recommended and Optional scores do not gate a capability.

Mandatory requirements gate any SATRE-compliant claim. The table below states the Mandatory requirements that apply to Controlled (L1), in words. Auditors can match each row to the specification.

**Deployed status.** The shipped assessment is a deployment-class baseline covering Controlled (L1); it is not an assessment of one named deployment. A deployment profile statement names the deployment and adds per-deployment evidence. The reference table's statuses and the committed assessment are reconciled: where the assessment records no resolving evidence, the row says “Not proven in the shipped assessment”. No row is scored 1 or 2 without dated, resolving evidence.

### Controlled (L1) against the Mandatory requirements

| Requirement, in words                                                              | Importance | Status and note                                                                                                                                                                |
| :--------------------------------------------------------------------------------- | :--------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| No dataset access without the data controller's agreement                          | Mandatory  | Through named project and dataset approval. The platform records the decision but does not create legal authority                                                              |
| Block copy-out through the system clipboard                                        | Mandatory  | Per deployment.                                                                                                                                                                |
| Shared services must not allow cross-project data access                           | Mandatory  | Per deployment. An instance boundary alone does not show it; each deployment demonstrates it                                                                                   |
| Mitigate and record risk from licensed software that contacts an external service  | Mandatory  | Per deployment. The deployment confirms the connection is secure and records its assessment                                                                                    |
| Block outbound internet by default                                                 | Mandatory  | Gap. Network restrictions vary by deployment, and an approved-destination list alone does not block other paths                                                                |
| Maintain and review significant security logs                                      | Mandatory  | Not proven in the shipped assessment. The tamper-evident chain is one part; storage controls, retained events and review are not all evidenced for this deployment.               |
| A policy on data deletion                                                          | Mandatory  | Per deployment, once retention rules are agreed and every data plane is covered                                                                                                |
| Reasonably prevent unauthorised data in or out                                     | Mandatory  | Not proven in the shipped assessment. Listed routes are refused and reviewed, but the assessment records no resolving evidence for this deployment.                                |
| Specify supported data categories                                                  | Mandatory  | Per deployment, stated against that deployment's security capabilities                                                                                                         |
| Unique accounts, verified identity and least privilege                             | Mandatory  | Not proven in the shipped assessment. Invitation acceptance verifies the named person, but the assessment records no resolving evidence for this deployment.                        |
| Multi-factor authentication for all users                                          | Mandatory  | Via the identity provider. It depends on the deployment's identity configuration                                                                                               |
| Documented disclosure control and an assigned checker responsibility               | Mandatory  | Not proven in the shipped assessment. The output airlock and named checkers exist; the assessment records no resolving evidence for this deployment.                              |
| A policy for outputs that cannot be checked by hand, including trained model files | Mandatory  | Trained model files are the hard case; the default is that they do not leave                                                                                                   |
| Document all features of the implementation                                        | Mandatory  | Not proven in the shipped assessment. This documentation is scoped to the deployment; the assessment records no resolving evidence.                                                |

&nbsp;

Public-involvement requirements 1.7.01 to 1.7.03 are Mandatory for TREs holding personal data. They are mainly the customer's obligations, supported by transparent deployment documentation.

Nuvolos adds two rules that SATRE does not require: at least one independent checker for Controlled, and a checker who differs from the requester. Nuvolos presents them as its own choices. SATRE requires that output-checking responsibility is assigned. It does not require checker independence.

## Shared responsibility

Responsibility is shared, and the deployment agreement sets the split. Each party operates the parts assigned to it.

| Area                           | Nuvolos or designated operator                                      | Organisation, controller or project                                                       |
| :----------------------------- | :------------------------------------------------------------------ | :---------------------------------------------------------------------------------------- |
| Data classification            | Supported storage and controls                                      | Classifies and authorises the data it controls                                            |
| Accounts and identity          | Unique accounts, multi-factor authentication, role model            | Verifies identity, manages membership, reviews access                                     |
| Project and dataset approval   | Workflow and decision record                                        | Decides eligibility, purpose and dataset approval                                         |
| Legal and governance decisions | Gate workflow and decision records                                  | Legal position, signatory authority, review rules and appointments                        |
| Output disclosure control      | Airlock, checks and decision records                                | Policy, checker and release-authority appointments                                        |
| Platform operations            | Assigned components, patching, backups and monitoring               | Any organisation or host components assigned to it                                        |
| Keys and custody               | Custody documentation and supported key model                       | Key choice and, where supported, key holding                                              |
| Data subject requests          | Roster, approval and deletion records that the organisation can use | Responds to data subjects as controller; any support from Nuvolos is set in the agreement |
| Incident response              | Controls, alerts, break-glass, and its own notification duties      | Its own response, and who is notified and within what period                              |
| Self-assessment                | A scoped, evidence-linked assessment                                | Reviews it and decides what assurance to accept                                           |

&nbsp;

For automated work, a named human sponsor is accountable for each agent. Agents run only in Controlled (L1), and only where the deployment has enabled them. Responsibility does not shrink as autonomy grows.

### Data subject requests and notification

The organisation answers data subjects as the controller. Nuvolos provides the records that the organisation draws on, such as the roster, approvals and deletion record. Any support beyond those records is set in the deployment agreement.

Who must be told of an incident, and within what period, comes from the deployment agreement and any legal duty.

### Limits

- Nuvolos does not give legal advice, verify signatures or decide whether processing is lawful.  
- Nuvolos does not decide whether the organisation must notify a regulator or a data subject.

## Incident response

The organisation names the people who own incident response. Nuvolos supplies detection, containment and accountable access.

1. **Detection.** Refusals, failed actions and control events are recorded. Alerts cover audit export failure, enforcement switched off and a stalled review queue.  
2. **Containment.** An operator, or an administrator for their own organisation, can pause automated work for one principal (an account or automated principal), one organisation or the whole deployment. A pause refuses new work. Running work stops only through a separate action.  
3. **Spending limits.** A budget is a financial limit on a resource pool. Whether it stops running work or only reports a balance depends on its type and the deployment. The deployment must state and evidence any enforcement. Stopping running work under an enforced cap is not a pause: a pause refuses new work and does not stop a running step. An agent run allowance is advisory unless the deployment states that it is enforced. A batch allowance may or may not act as a hard cap. Budgets do not reserve capacity.  
4. **Privileged access.** Operators reach protected data only through break-glass.  
5. **Notification.** The agreement and any legal duty set who is told and within what period.  
6. **Learning.** Findings change controls and processes.

Some disclosure paths lie outside what a platform can prevent. These include a photograph of a screen, retyping, and a person with legitimate access who copies what they see. Nuvolos records these as residual risks.

### Limits

- Nuvolos does not claim that a pause halts running work at once.  
- Public reporting of incidents and near misses is a recommended practice. It is not a fixed platform behaviour.

## DPIA and ethics support

The organisation performs and owns any data protection impact assessment. Nuvolos keeps records that the assessment can draw on. Each deployment states which records it provides. Nuvolos does not perform the assessment and does not state its outcome.

| Record                                    | What it supports in the assessment                                       |
| :---------------------------------------- | :----------------------------------------------------------------------- |
| Project purpose and approval decision     | The stated purpose, the eligibility decision and the approvers           |
| Dataset approvals and versions            | Which data, and the decision-only version records; no published version  |
| Agreement record                          | Version, signatory, status, effective and expiry dates                  |
| Protection level and plane coverage       | The level, the planes covered, and any combination refused at onboarding |
| Access roster with origin                 | Who can reach what, and why                                              |
| Decision records and receipts             | What left the project, who decided, and what content was reviewed        |
| Deletion record                           | What was removed on each plane, and what remains                         |
| Key-custody map and subprocessor register | Who holds keys, and which vendors and regions apply                      |

**Deployed status [NOT IN THIS RELEASE].** No ethics-approval document is held. Where the deployment enables the ethics checkpoint, a bounded reference is recorded on the project; that reference is not the approval and shows only that an external process was cited. No DPIA plane-coverage record or project DPIA record is held. The organisation keeps DPIA and ethics documentation outside the platform; the deployment profile statement lists which DPIA inputs it supplies.

### Limits

- The records show who decided and when. They do not show that processing is lawful.

## Public and gated evidence

Nuvolos separates public explanation from gated evidence. The public area describes controls, scope and responsibilities in plain language. The gated evidence is an organisation-specific pack, released under the organisation's agreement.

The pack read embeds the SATRE assessment and the Five Safes index. Its nine-item index marks the other eight items `not_provided` with a named carrier and gap; the index is the authoritative list. Every document states its scope, version and date. Organisations can request the evidence their due-diligence process needs.

**Deployed status.** The pack page is readable without a review. Markdown and PDF pack downloads are refused with `governance_not_reviewed` until the assessment has a named `security_lead` review and a non-future `reviewed_at` within 90 days. The refusal states whether the review is missing (`security_lead_review_missing`), has no date, is dated in the future, or is stale, so a compliance reader knows the gate and its reason rather than finding an unexplained download failure. A reviewed pack whose cited evidence is stale is refused for the same reason (`stale_cited_evidence`).

## What Nuvolos does not claim

- **No tamper-proof audit.** The trail is tamper-evident and unsigned.  
- **No operator blindness.** Operator access is accountable and time-limited.  
- **No air gap.** Locked (L2) and Enhanced (L3) restrict network access but are not an air gap.  
- **No outbound-internet block in Controlled by default.** Controlled does not yet meet every Mandatory SATRE requirement, and outbound internet is not blocked by default. Block levels may be increased granularly to SATRE requirement levels inside Controlled on a per-deployment basis.  
- **No control over external model providers.** An external model call discloses its content. Nuvolos cannot control what the provider does with it. Without an agreement, its retention and training use is unknown.  
- **No session control over pixels.** Clipboard and transfer controls do not stop screenshots, photographs or retyping.  
- **No universal residency or fixed retention.** Both are per-deployment commitments.  
- **No service-level or turnaround guarantee,** unless the organisation agrees one and it is measured.  
- **No "fully erased" claim** while a residual data plane remains.  
- **No cryptographic proof of release** while receipts are unsigned.  
- **No automatic authority** from a platform role, creator label or administrator role.  
- **No auto-approval.** Missing approvals, empty reviewer lists, unavailable reviewers and expired decisions hold or close the action.  
- **No signature service** and no power to bind the organisation.