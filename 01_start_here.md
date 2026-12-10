# Start here

This page explains what a Nuvolos Trusted Research Environment (TRE) is and how it is built. It is for every reader, including researchers, project owners, data custodians, output checkers, infrastructure operators and legal reviewers. It shows which protections apply at each level, who acts at each stage, and what Nuvolos does not promise.

## What a Nuvolos TRE is

A **Nuvolos TRE** is a governed project for working with sensitive data. Researchers analyse the data inside the project. Results leave only through a checked process. The environment is one part of a wider arrangement that includes people, data, settings and outputs.

Nuvolos organises work into organisations, spaces and instances. A TRE project is one space with a protection level, and that level applies to everything in the space. Four levels exist:&nbsp;

1. Open (L0),&nbsp;  
2. Controlled (L1),&nbsp;  
3. Locked (L2) and&nbsp;  
4. Enhanced (L3).&nbsp;

Open is ordinary Nuvolos. It is not a TRE. The other three are valid TRE levels.

> **Release availability.** This release offers Open (L0) and Controlled (L1)
> only. Locked (L2), Enhanced (L3), researcher batch mode, contained reviewer
> sessions and L2/L3 dual control are **target-state and not offered**.
> Paragraphs marked *Target model* describe them; do not rely on them until the
> deployment's profile statement records the capability.

The machine-readable deployment limits profile (`tre.deployment-limits/v1`)
records `tiers` as `partial`, and `l2_l3` and `batch_mode` as `not_in_release`.

### The Five Safes

The Five Safes frame the whole arrangement: safe people, safe projects, safe settings, safe data and safe outputs. No single control establishes trust across all five. The table shows what Nuvolos provides for each Safe, and what the organisation provides. Check each deployment's evidence before relying on them.

| Safe          | What Nuvolos provides                                                                                                                                                                                         | What the organisation provides                                                 |
| :------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :----------------------------------------------------------------------------- |
| Safe people   | Named accounts on the deployment's identity provider. Multi-factor authentication is intended and depends on the deployment's identity configuration. Audit trail records grants, changes and revocations where a writer exists; the audit page lists event classes with no writer. | Eligibility and training checks, and the named people who approve access.      |
| Safe projects | One space per project, with a server-enforced protection level. Project approval and dataset approval are designed as separate decision records.                                                              | The project's purpose, conditions of use and approval decisions.               |
| Safe settings | The protection level applies to every instance, workload and data path. Network, software and session controls follow the level.                                                                              | Choosing the level that matches the data and its risks.                        |
| Safe data     | An import custody record over existing platform snapshots, and documented encryption and key custody for each data plane; intake, dataset-version publication and read-only mounts are target-state.            | The legal basis, the data classification and the accuracy of what is approved. |
| Safe outputs  | An output airlock with a frozen manifest, advisory checks and identity-bound delivery.                                                                                                                        | Qualified, independent checkers, and the data owner's release decisions.       |

&nbsp;

### Shared trust

Nuvolos provides technical controls and evidence. The data controller and the organisation stay responsible for approvals, lawful use, training, checking and oversight. The operator of the deployment may be Nuvolos, the customer or a partner, as the deployment agreement sets out.

### Responsibility posture

Nuvolos states which controls are enforced, which are not, and where responsibility sits. A control counts only where the deployment shows evidence for it. SATRE informs the design. SATRE is a self-assessment of one operated deployment. It is not a certificate for the product.

## How it is built

The platform enforces each mechanism on the *server side*. A rollout setting controls when a level is offered. It never changes what the level enforces.

### Organisation, space and instance

An organisation is the administrative container for a customer. It groups spaces, members, billing and administration. Organisation roles do not approve access to sensitive data.

A space groups work. A TRE project is one space. A dataset space is a different use of a space: it is a curated data asset that holds versioned datasets, not a working environment. An instance is a work area inside a space, holding files and applications. An instance is *never* a security boundary on its own.

### One project, one space

One TRE project is one space. The space carries the protection level, and the level applies to every instance, workload and data path in it. Two different projects stay separated, including where they share platform services.

Moving data between projects, or out of a project, crosses a governed boundary. Creating a snapshot inside a project does not cross one. In a TRE setting, copying or distributing material to another space needs two decisions: a source-space export decision and a destination-space import decision. In this release a cross-space transfer into a Controlled destination is refused before any import decision, and a copy out of a Controlled space is refused; same-space copies do not cross a boundary. The two-decision route is target-state.

### Data planes

Each place where data can sit has its own rules. These places are called data planes. They include instance files, tables, bulk storage, customer-owned storage, snapshots, backups, compute-side scratch space, logs, staging areas and AI artefacts. Each plane is either covered by the project policy or refused.

A data path is anywhere data can sit or move. That covers a data plane, or a route such as a network connection or an integration.

If a deployment cannot cover a plane to the level's standard, that combination is refused at onboarding. A plane is never treated as safe only because it sits inside an instance.

### Import airlock

> **Status: [NOT IN THIS RELEASE] — import intake.** This deployment records an
> import request as an evidence-only custody decision over an existing, live,
> non-development platform snapshot. It does not quarantine or copy bytes, run
> or gate checks, execute intake, publish a dataset or expose a read-only mount.
> External upload, URL fetch and object-store attach are refused. Approval
> records the decision and binds one decision-only dataset-version record to
> the snapshot and request digest; that record is not a publication or a mount.
> These are target-design capabilities.

The import airlock is the governed route for data, code and other inbound material. It applies at Controlled, Locked and Enhanced. The target design is a per-request quarantine with configured checks and a published read-only version. This release does not execute it; see the status block.

#### Target model

Configured checks run and record their results. A custodian who is not the requester decides: approve, return for changes or reject, under the data owner's authority. A failed or missing required check blocks approval. The import fails closed.

The limits profile records this deployment's position: `intake` and `checks`
are `not_in_release`, and `import_planes` is `partial` (a live
non-development platform snapshot only).

### Output airlock

> **Status: [PARTIAL] — output airlock.** This release enforces a frozen
> selected-item manifest with checksums, a data-owner source approval bound to
> the request fingerprint, one assigned checker decision with a read-only
> inline view of the selected files, and single-use expiring delivery. It does
> not enforce a staging-area census (the manifest is the requester's
> selection), a separate L1 release-delegation grant, a contained reviewer
> session, or L2/L3 dual control. A coverage gap is not releasable. The
> delivery link must authenticate the named recipient.

The deployment limits profile records `checker_content` as `available`: the
assigned checker has a read-only inline view of the selected files.

The output airlock is the governed route for results that leave a project. The requester stages the exact files. The request is bound to a manifest that lists every selected item with its checksum; it is not a staging-area census, so a staged file the requester did not select is neither in the manifest nor released. Automated checks report against that manifest, but they never decide. A named human checker decides.

Approved bytes go to one authorised recipient, through a single-use link that expires. The link is bound to the named recipient's identity.

Any change to the bytes invalidates the approval. A timeout never releases anything. The table shows the request states.

| State                | Meaning                                                                                                  | Next states                                                                |
| :------------------- | :------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------- |
| Submitted            | The frozen manifest is accepted, and checks are pending or complete.                                     | In review; withdrawn or expired                                            |
| In review            | The assigned checker is reviewing the selected manifest and the inline content view.                      | Decided; expired                                                           |
| Decided              | Approve, return for changes or reject is recorded with reasons.                                          | Delivered (approve); submitted again (return for changes); closed (reject) |
| Delivered            | The authorised recipient retrieved the approved content.                                                 | None                                                                       |
| Withdrawn or expired | The requester closed the request, or the escalation clock (the deadline for an overdue request) ran out. | None; this is never a release                                              |

### Remote-desktop sidecar at Controlled

For covered applications at Controlled, no application interface reaches the user's browser directly. Each interactive application, such as a notebook, web IDE, statistical tool or desktop, runs in its own container. A named, unprivileged sidecar in the same workload renders the application in an isolated browser or desktop session (an interactive application session) and streams the screen to the user.

The application listens only inside the workload, and only the sidecar is reachable from the user's device. The sidecar sets the clipboard and transfer defaults for the session it renders. On covered channels, clipboard and transfer attempts are logged with direction, size and outcome, never content. Check deployment evidence for channel coverage.


| Control                                                    | Default                                                                              |
| :--------------------------------------------------------- | :----------------------------------------------------------------------------------- |
| Copy-out from the application session to the user's device | Blocked by default; an explicit per-space policy may allow a capped transfer.        |
| Paste-in to the session                                    | Allowed up to a size limit, and logged. Project policy can block, limit or allow it. |
| File transfer in either direction                          | Blocked. Files move only through the airlocks.                                       |
| Downloads and printing from the in-session browser         | Disabled.                                                                            |
| Direct address of the application                          | Not exposed.                                                                         |

&nbsp;

> **Status: [PARTIAL] — session controls.** Copy-out is blocked by default on
> covered KasmVNC sidecar channels; an explicit per-space policy may allow a
> capped transfer instead. Guacamole and direct web-IDE iframes are uncovered
> because the browser owns the clipboard. Paste-in follows the per-space policy
> (block, limit or allow), bounded by the deployment byte cap; the Controlled
> default is `limit` at that cap. Clipboard audit records every allowed and
> refused attempt from this release, with direction, size and outcome, never
> content. Contained reviewer sessions and L2/L3 dual control are not offered.
> The limits profile records `clipboard_coverage` as `partial` because the
> browser-owned channels remain uncovered.

An application that cannot run behind the sidecar is not offered at Controlled. An exception is possible only when it is recorded on the verdict page.

Nuvolos lists browser surfaces and web IDEs without a server-side control point as uncovered. It does not count them as protected.

### Batch at Locked

*Target model (not in this release).*

At Locked, researchers may only submit analysis code as batch jobs. Each job runs against approved, versioned, read-only inputs, on approved and pinned software, in isolated storage. There are no interactive researcher sessions, no direct internet and no outside model or API calls.

Researchers follow progress and consumption through the run record. Outputs stay inside the project until they pass the output airlock. Output checkers review them in a contained reviewer session, where content can be inspected but not downloaded. AI and ML batch jobs are possible where the approved software and resources allow.

### Audit trail

Audit trail records grants and revocations, approvals, refusals, exports, imports, operator access, agent actions and enforcement changes where a writer exists. The audit page's class-coverage statement lists event classes that have no writer in this release. Each record names the acting person or AI agent and the decision or event. Records never contain bearer tokens, delivery links, passwords, API keys or sensitive data content.

The trail is append-only and tamper-evident. It is not tamper-proof, and its records may be unsigned. Tenant administrators and auditors can read their own tenant's trail. A tenant may cover more than one organisation. The trail can be exported to the customer's own destination or SIEM. Evidence starts when capture starts. History that was never recorded is not backfilled.

### Verdict page

The verdict page shows one state for each control in each cluster class. A cluster class is the infrastructure the deployment runs on, such as a shared cluster class or a dedicated tenant environment. A state is enforced, not enforced, not proven or not applicable. Missing evidence displays as not proven. Evidence that has gone out of date displays as stale. The page errs towards under-claiming, so it is the reference for what is enforced where.

### Limits

- Nuvolos does not block screenshots, photographs, screen recording or manual retyping at any level.  
- The sidecar controls clipboard and file transfer on covered channels. It does not control what appears on screen, and streaming adds latency.  
- Paste-in brings data into an interactive session. The per-space policy decides whether it is blocked, capped or allowed, under a deployment-wide byte cap. Contained reviewer sessions block it in the target model and are not offered in this release.
- Instances share their project's level. Narrower instance permissions cannot widen access beyond the project level; whether a narrower role is an enforced read barrier depends on deployment evidence.  
- The audit trail is tamper-evident, not tamper-proof. Verdict claims are made per deployment.
- The verdict page carries the machine-readable `tre.deployment-limits/v1` profile. It records `tiers`, `import_planes`, `intake`, `checks`, `batch_mode`, `l2_l3`, `software_request`, `master_encryption` and `tenant_scope`, and records `checker_content` and `grant_expiry` as `available` and `clipboard_coverage` as `partial` because the browser-owned channels remain uncovered.
- Delivered controls stated here: covered KasmVNC copy-out is blocked by default and capped only by an explicit space policy; paste follows the space policy under the deployment byte cap; the assigned checker has a read-only inline view of the selected files; grant start and end windows are recorded, reflected in effective access, and the profile records `grant_expiry` as `available`.

## The four protection levels

Each level adds controls to the one below it. Each level that is offered is enforced for every instance and data path in its project; this release offers Open (L0) and Controlled (L1) only, and the L2/L3 columns below are target-state.

|                 | Open (L0)                                     | Controlled (L1)                                                                                                                             | Locked (L2) *Target model (not in this release).*                                                                       | Enhanced (L3) *Target model (not in this release).*                                                                                     |
| :-------------- | :-------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------ | :---------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------- |
| Intended use    | Teaching and open science.                    | Interactive research with governed import and export.                                                                                       | Batch analysis of sensitive data under the data owner's conditions.                                                     | Batch analysis that needs dedicated placement and tighter operations.                                                                   |
| Sessions        | Ordinary sessions.                            | Interactive applications, delivered through the remote-desktop sidecar.                                                                     | No interactive researcher sessions. Batch jobs only, plus contained reviewer sessions for checkers.                     | As Locked.                                                                                                                              |
| Software        | Any image the platform offers.                | Supported applications. An enforced approved-image list and a per-space software request path are target-state; neither is promised.        | Approved, pinned software on isolated storage.                                                                          | As Locked, on a dedicated deployment.                                                                                                   |
| Network         | Ordinary platform egress.                     | Policy-defined destinations. Outbound internet is not blocked by default.                                                                   | No direct internet. Only approved essential internal services are reachable.                                            | As Locked, with tighter deployment isolation.                                                                                           |
| AI and agents   | Ordinary platform use, with no TRE assurance. | Agents with their own identity and a named sponsor. Outside model endpoints only under a policy approved by the data owner and the project. | No outside model or API calls. No runtime agents. AI and ML batch jobs allowed where the approved software permits.     | As Locked.                                                                                                                              |
| Import          | Ordinary uploads and integrations.            | Import custody record over existing snapshots; no intake, checks or publication in this release.                                            | Import airlock.                                                                                                         | Import airlock.                                                                                                                         |
| Output checking | Ordinary downloads, links and exports.        | Output airlock, with at least one qualified independent checker.                                                                            | Output airlock, with two independent checkers who both approve, working in a contained reviewer session.                | As Locked.                                                                                                                              |
| Operator access | Existing platform operations.                 | Break-glass only, with a ticket, a second approver, scope, expiry, notice to the designated tenant contact and a record.                   | As Controlled, tightened. Operators can still reach project data under break-glass; operator blindness is not promised. | Scoped, time-limited and dual-authorised. Still not operator-blind.                                                                     |
| Key custody     | Platform default.                             | Platform default, documented.                                                                                                               | Documented custody for each data plane.                                                                                 | Per-plane encryption with documented custody. Customer-managed keys only with full coverage of the storage in scope for the deployment. |
| Deployment      | Ordinary platform.                            | Per deployment, with evidence per cluster class.                                                                                            | Per deployment, with evidence per cluster class.                                                                        | Dedicated deployment.                                                                                                                   |
| Main limit      | No TRE assurance.                             | Pixels can still be captured, and outbound internet is not blocked by default.                                                              | Reviewer sessions are still interactive sessions, and interactive working is not offered to researchers.                | Not operator-blind, not air-gapped, and no confidential computing.                                                                      |


> **Status: [PARTIAL] — break-glass.** Scope is one named tenant connection.
> Break-glass impersonates that connection for the grant lifetime; the operator
> inherits everything the target can reach. The ticket, second approver, expiry
> and target connection are recorded. Tenant notification goes to the
> designated tenant contact; recorded tenant managers/guardians are the
> fallback when no contact is designated. A notice that finds no contact is
> recorded as partial or failed, never as sent. A contest alerts support and
> does not revoke access.

Limits

- Levels go up with re-approval. They never go down in place. A lower level needs a new space that receives only approved material, moved through the airlocks.  
- Enhanced adds dedicated placement and tighter operator access. It does not add air-gapping, hardware confidential computing or remote attestation.

## Lifecycle of a TRE project

Each project moves through seven stages. Each stage has named actors. No sensitive data enters or leaves a project before the stage that allows it. Only Open and Controlled are offered in this release; the Locked (L2) and Enhanced (L3) descriptions below are target model.

1. **Request and approval.** The project owner proposes the purpose, people, datasets, resources and agreement, and names a project manager. Nuvolos records required legal and data-controller decisions separately from the project approval.  
2. **Set up.** An authorised platform user creates the space at the chosen level. The infrastructure operator confirms that the level and resources are supported. Unsupported combinations are refused.  
3. **Import.** A requester submits an import request. In this release the request records an evidence-only decision over an existing platform snapshot; no bytes are quarantined and no checks run. A custodian who is not the requester records the decision: approve, return for changes or reject.  
4. **Work.** Researchers use the tools the level permits. At Controlled they work in interactive sessions. At Locked they submit batch jobs and read the run record.  
5. **Output.** The researcher selects the exact files and submits an output request. At Controlled, the data owner's source approval is bound to the exact request fingerprint, and one assigned qualified checker records the disclosure decision. Release is a separate act: the data owner or an effective `RELEASE_AUTHORITY` holder mints the single-use delivery link after that decision. No separate per-request release-delegation grant exists in this release. At Locked (target model), two independent checkers must both approve and neither may release.
6. **Operate.** Nuvolos records access, approvals, refusals, exports and operator actions. Operators act only under break-glass, with a second approver who is not the operator requesting access.  
7. **Close out.** Access ends. Outstanding outputs leave only through the output airlock. A project writer records a structured disposition and residual window for each of the eight data planes; an independent approver approves execution; a `CLOSEOUT_EXECUTOR` revokes access, stops observed sessions and runs, and records the checks before the project becomes `Closed`. The close-out record names any residual copies and their expiry windows. The delete actor cannot be the close-out decider.

The project state gates protected work at import/export submission, file mutation, application start, run submission and instance creation. Download is refused separately by the controlled tier and export gate. A suspended project refuses new work; a closed project refuses all. Close-out is two-stage: approval authorises execution, and `Closed` is written only after access revocation, observed workload stop, unresolved outputs and per-plane disposition are recorded.

### Limits

- Nuvolos does not promise a decision time for any request. Waits are measured and shown.  
- Deleting a visible file does not prove that every copy is gone. Backups and replicas may persist until their documented expiry.

## Who does what

Each role has a defined job and a list of things it never does. The platform records the governance assignments and role states described below. No platform role creates a governance role on its own.

> **Status: [PARTIAL] — governance assignments.** The platform records
> time-bounded governance assignments (`DPO`, `LEGAL_REVIEWER`,
> `ORG_OVERSIGHT`) with duty, scope, nominator, start and end, identity-bound
> acceptance, status, revocation and bounded advice. An assignment grants a
> metadata-read or oversight capability, never data access. Project approval
> and tier decisions accept a live `PROJECT_OWNER` (not the requester), an
> effective `ORG_OVERSIGHT`/organisation manager, or, for a tier decision, a
> `WORKSPACE_LIFECYCLE` holder; close-out execution requires
> `CLOSEOUT_EXECUTOR`, and the executor cannot be the decider. Legal-condition
> review is enforced only where the deployment policy requires it (off by
> default). Ethics approval, DPIA records and recusal records remain outside
> this release. A `GUARDIAN` is a platform read/review role, not the DPO.

| Role                    | Does                                                                                                       | Never does                                                                                            |
| :---------------------- | :--------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------- |
| Project owner           | Sets the purpose and terms, nominates the project manager, and owns requirements and budget.               | Approves its own request, or signs for the organisation without separate authority.                   |
| Project manager         | Requests membership and delegated role changes; recording them requires `MEMBERSHIP_ADMIN` or an organisation manager. | Invites or changes roles on its own authority, approves its own changes, or widens its own scope.     |
| Data controller         | Decides whether the project may use a dataset, and on what terms.                                          | Gains legal status from a platform role.                                                              |
| Data custodian          | Holds custody duties under the controller's instructions. Records import custody decisions as a non-requester human. | Approves its own request, or approves on an agent's recommendation.                                   |
| Data owner or delegate  | Sets release conditions and holds release authority under the data agreement.                              | Receives release authority from an administrative role alone.                                         |
| Researcher              | Runs approved analysis, submits imports, batch jobs and output requests.                                   | Approves a dataset, or checks its own output.                                                         |
| Output checker          | Reviews the selected manifest and has a read-only inline view of each selected file; records approve, return for changes or reject. | Checks its own request, or an agent's output that it sponsors. Machine identities are never checkers. |
| Agent sponsor           | Creates, scopes and revokes an agent, and is accountable for what it does.                                 | Checks the output of an agent it sponsors.                                                            |
| Infrastructure operator | Provisions the environment, capacity and guardrails, and acts under break-glass when authorised.           | Reads protected data outside break-glass. Provisioning does not confer data access.                   |
| Auditor                 | Reads the tenant's audit trail and evidence within the agreed scope.                                       | Changes records.                                                                                      |

## Principles

- **Fail closed.** When a check, a checker or capacity is missing, the answer is wait or no. A timeout never releases material.  
- **No self-approval.** A requester never decides their own request. Agents and machine identities never approve, check or release.  
- **Humans decide, checks assist.** Automated checks report evidence against a frozen record. A named person records the decision.  
- **Enforced means enforced.** A control counts only where the platform enforces it and evidence supports it. Warning-only paths are not enforcement.  
- **Evidence over percentages.** Claims rest on evidence for a named deployment. Missing evidence shows as not proven, never as green.  
- **Levels go up, never down in place.** Raising a level needs re-approval. Lowering one needs a new space and an airlock migration.

## What Nuvolos does not promise

- A turnaround time for any approval, check or delivery. Contractual timing, if any, sits in the organisation's service agreement.  
- Certification. SATRE is a self-assessment of one operated deployment.  
- Operator blindness at any level.  
- Universal data residency or fixed retention. Both are documented per deployment.  
- Complete erasure while a copy remains. Deletion is reported per data plane, and residual copies are named.  
- That no data can ever leave a project. Screenshots, photographs and retyping remain possible at every level.  
- <!-- gdoc_comment_begin: c1 -->That outbound internet is blocked by default at Controlled.<!-- gdoc_comment_end: c1 -->  
- Nuvolos does not promise interactive working at Locked or Enhanced. Contained reviewer sessions are contained and logged, but they are still interactive sessions. Output checkers view content on screen, and screenshots, photographs and retyping remain possible.  
- A tamper-proof audit trail. Records are tamper-evident and may be unsigned.  
- Air-gapping, hardware confidential computing or remote attestation at Enhanced.  
- That budgets reserve capacity. A budget is a financial limit, not automatically a hard spending cap. Whether it stops running work depends on the deployment.  
- That a paused agent stops at once. Pause blocks new submissions and dispatches. A running step stops only through a separate action, with an observed outcome.  
- That instructions given to an agent are a security control. Prompt injection is not solved.

## Where to read next

Each guide is written for one reader and stands on its own. Read your own guide first, then the glossary for any term you don't know.

| #    | If you are…                                                               | Read                                                             | You will learn                                                                                                                                     |
| :--- | :------------------------------------------------------------------------ | :--------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------- |
| 02   | Project owner, project manager, checker, custodian or space administrator | [02_for_project_teams.md](02_for_project_teams.md)               | Permissions, set-up, access reviews, custodian and checker workflows, resources and budgets, level changes, close-out                              |
| 03   | Researcher or data scientist                                              | [03_for_researchers.md](03_for_researchers.md)                   | Your environment, sessions, software, batch jobs, output requests, disclosure checks, worked examples, budgets, what to do when blocked            |
| 04   | Compliance officer, data protection officer, legal reviewer or auditor    | [04_for_compliance_and_legal.md](04_for_compliance_and_legal.md) | Five Safes mapping, audit records, lifecycle states, governance gates, agreements, separation of duties, SATRE, evidence pack, what is not claimed |
| 05   | Anyone                                                                    | [05_glossary.md](05_glossary.md)                                 | Plain definitions of every term used                                                                                                               |

&nbsp;

