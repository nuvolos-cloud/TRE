# For Project Teams

This document is for people who run a Nuvolos project day to day. They include project owners, project managers, data custodians, output checkers and workspace administrators and membership administrators. It describes the TRE experience.

## Roles in a project

Your organisation assigns governance duties. People outside the tenant take part as guests, for the roles and duties listed in 06 §3 only, and never with data access. Platform grants are issued separately, each within a defined scope, and each takes effect only when the person accepts it. One person can hold several roles where the separation rules permit. A job title alone grants no authority and no access to data.

| Role                              | What you do                                                                                                                                                        | What you cannot do                                                                                                                                                                                                                    |
| :-------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Project owner                     | Set the project's purpose, terms and funding. Approve each person for a data-use grant. A sole owner who is also a researcher approves their own grant only through the small-team route. Switch on pay-as-you-go for the space. Nominate the project manager. Own the expected outputs. Approve model providers and egress destinations with the data owner. Each one also needs the information asset owner's conditions or the controller representative's authorisation, given by a third person.                                                              | Sign for your organisation unless it gives you that authority. Approve your own access, requests or exports. Execute close-out.                                                                                                                                    |
| Project manager                   | Coordinate the project, write and submit it, suspend it, resume it once an independent project approver records the resume decision and the suspension reason is cleared (see Suspension and the freeze), and request changes. Invite people or change roles only with a separately granted membership grant.                                             | Read project data because you manage it. Approve, invite or change roles on your own authority. Widen your own scope or execute close-out.                                                                                                                                           |
| Data custodian                    | Decide each import request: approve, return or reject it. Approving a dataset version publishes it. Sign each close-out plane's disposition and the key disposition with the platform operator, before approval. View quarantined files for the imports you decide, under review access.   | Decide an import you requested, or approve a dataset version you requested or created. Source-approve an export. Agree access or set conditions. Gain researcher access to an instance by custody alone.                                                                                                                                               |
| Data owner            | Give source approval for each export request, bound to its exact request fingerprint. Give new-dataset admission for a dataset new to the project at Locked and above, before its first mount and before any data-use grant there. Approve a recorded exception to a failed statistical check. Nominate release delegates. Set the uninspectable-output policy and the disclosure thresholds. Co-approve model providers and egress destinations with the project owner. Release an approved output.                                                                                                       | Act beyond the terms of the data agreement. Decide dataset access, set dataset conditions or approve dataset versions. The controller representative agrees access, and the information asset owner sets conditions. Source approval is not release, and no delegate gives source approval.                                                                          |
| Release delegate (`RELEASE_AUTHORITY`) | Release an approved output against a current source approval that matches the exact request fingerprint. A live data owner nominates the delegate. | Give source approval. Release an output you requested. At Locked (L2) and Enhanced (L3), release an output you checked. |
| Researcher                        | At Controlled (L1), work in an instance with an instance role and a data-use grant. At Locked (L2) or Enhanced (L3), run batch jobs with `BATCH_RESEARCHER` and a data-use grant. Command runs also need the data-use grant. Submit results for review.                                                                                                 | Release results. Approve datasets. At Locked (L2) or Enhanced (L3), start an interactive session.                                                                                                                            |
| Output checker                    | Decide whether to approve, return or reject each staged output. At Controlled (L1), one checker reviews. At Locked (L2) and Enhanced (L3), two checkers review independently.                                                                                                    | Check your own request, or an output from an agent you sponsor. Release output. A checker decision never releases. At Controlled (L1), a checker may release only as a data-owner-backed release delegate who did not give source approval. At Locked (L2) and Enhanced (L3), neither checker releases. |
| Agent sponsor                     | Create and revoke an agent, and be accountable for what it does. At Controlled (L1), an agent key is minted from your MFA sign-in, lasts 12 hours and is renewed through workload identity. The agent may submit requests but never reviews, decides or releases. An agent run acts under the sponsor's data-use grants and stops when they lapse.                                                                                                   | Check the output of an agent you sponsor.                                                                                                                                                                                             |
| Workspace administrator or membership administrator | Create empty instances under the workspace grant (`WORKSPACE_LIFECYCLE`), or administer invitations and role changes under the membership grant (`MEMBERSHIP_ADMIN`). Each grant is named, scoped and accepted by its holder. | Gain editor access, decide data use, grant yourself access or exceed the grant's scope. Holding either grant gives no data access.                                                                                                 |


Nuvolos records these assignments and their status. It does not create legal authority. The **Created by** label is display metadata, derived from the space creator, and is not a governance role. At Controlled (L1) and above, creating a space does not give the creator editor access to its instances. The broad space-administrator role carries authority only at Open (L0). If an organisation has no live organisation manager, the customer's deployment-agreement signatory requests a new one in writing. Two platform operators verify that request against the signatory named in the deployment agreement, through a separate channel, and then create the manager. Every tenant contact (reviewer, auditors and live duty holders) is notified at once, and any of them can contest the appointment during a 72-hour cooling-off period. The recovered manager is pending and holds no authority until that period ends without a contest; a contest stops the recovery and opens an incident review. At Locked and above, a new manager's first appointments need `ORG_OVERSIGHT` co-approval. The change is recorded in your tenant's trail. Projects keep running, but actions that need an organisation manager wait (06 §5.1).

**Break-glass** is the application route by which a platform operator acts as one tenant connection, for one ticket, to read and repair. It carries no decision power. Platform operators reach protected data only through break-glass in the application or a privileged-access grant on infrastructure. Both need a ticket, a second approver, an expiry, a record and tenant notice. The window is one hour at Open, Controlled and Locked, and 15 minutes at Enhanced. A longer need is a new request with a new second approval. Your tenant is notified, every action is recorded, and a contest opens an incident review. A platform operator takes no tenant governance decision and has no standing access to project data. The only exceptions are the platform-scope grants and the creation of an organisation manager at onboarding or by recovery. Two platform operators can also apply a protective freeze to a project or tenant after detecting a compromise. The freeze stops running work, revokes live delivery links and holds records. The tenant is notified at once, and the freeze lifts after 24 hours unless the tenant declares an incident. At Enhanced, the `BREAK_GLASS_REVIEWER` approves the access before it starts. The one exception is the Enhanced emergency exception: two platform operators approve, the reviewer is notified at once, access is limited to the named operations within a 15-minute window, the use is reviewed with the tenant within 24 hours, and every use is counted and logged on the verdict page. A platform operator can bypass only a control that the evidence record marks as bypassable, and at Enhanced a bypass that could reach tenant data needs the reviewer's approval before it starts. At Locked, the tenant may opt in to the same approval. At every level, the reviewer can end a live grant. The reviewer takes no decision about projects or data. If no reviewer is nominated, the notice goes to the organisation managers. Any other privileged access is granted on demand for a ticket, approved by a second person, time-limited and recorded, and the tenant is notified when it reaches their data.

## TRE permissions matrix

A grant must be held at the relevant scope before the action is allowed. A governance title alone is not a grant. A manager can hold separately granted membership, lifecycle or resource grants. Holding them does not make someone an ordinary space administrator or give them data access. Required independent decisions, identity binding, acceptance and dataset approvals still apply. At Enhanced (L3), the technical administrator is a person holding `WORKSPACE_LIFECYCLE` or resource-pool `MANAGER` for the project. It is not the Open-level space administrator.

**Data access** means reading or working with project data in an instance or a job. It needs a data-use grant together with an instance role or `BATCH_RESEARCHER`. **Review access** is recorded sight of the content under review, bound to one request. An assigned checker, a job-input checker or a custodian reviewing a quarantine holds it, and it needs no data-use grant. **Metadata** is a record that holds no data content: identifiers, roles, decisions, times, sizes and fingerprints. File names, prompts, responses and log text are content.

**Membership and workspace grants.** These grants are issued at an exact space or organisation scope: `MEMBERSHIP_ADMIN`, `WORKSPACE_LIFECYCLE`, `ROSTER_VIEW`, `RELEASE_AUTHORITY`, `CLOSEOUT_EXECUTOR`, `LEGAL_METADATA_READ` and `ORG_OVERSIGHT`. These are the seven grants. The data-use grant is separate: data access needs it together with an instance role or `BATCH_RESEARCHER`. A grant is authority only. It grants no instance editor role and no access to project data, except the data-use grant. At Controlled (L1) and above, `SPACE_ADMIN` carries no authority and does not imply instance editor. Creating a research space does not give the creator data access. Invitations and role changes require `MEMBERSHIP_ADMIN` or an organisation manager; a `PROJECT_MANAGER` alone cannot invite or change roles. Owner nominations need identity-bound acceptance. Resource administration is the resource-pool `MANAGER` role, and no separate grant exists for it. Grants carry recorded start and end times. A grant stops authorising at its end time, and an expiry sweep marks it expired. Each grant is pending until its holder accepts it. Any holder may resign a role, grant or duty. A grant ends at once. A role or duty the level requires ends when a successor accepts or after 14 days, whichever is first, except at Locked and above as set out below. While the seat is empty, the actions that need it are held and the project is not suspended. The last organisation manager's resignation takes effect only when a successor accepts. At Locked and above, the resignation of the last `AUDITOR` or `BREAK_GLASS_REVIEWER` (or of any reviewer at Enhanced) takes effect only when a successor accepts or `ORG_OVERSIGHT` approves it, and `ORG_OVERSIGHT` is notified. At Controlled, the 14-day rule applies, with notice.

| Action                  | Responsible grant, role or assignment                                                                                                 | Boundary                                                                                                                                                                                                                   |
| :---------------------- | :----------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Create an instance      | Workspace lifecycle (`WORKSPACE_LIFECYCLE`). A manager may hold it only where the level allows the combination. | Creates an empty instance. It grants no editor or data access. It is allowed while the project is `draft` or `submitted`, before activation. At Enhanced (L3), the holder is not the project owner or manager.                                                                                   |
| Invite people           | Membership administration (`MEMBERSHIP_ADMIN`). A project manager may hold it if separately granted.                                                               | Invitations are scoped and bound to an identity. Sending one is not a grant. The resulting grants stay pending until the project is active. Only someone who could grant the invitation's roles can revoke or resend it.                                                                                                                                               |
| Change instance roles   | Membership administration, for the grant types and instance concerned.                                                               | Required independent approvals and acceptance come before a grant takes effect. No one can self-grant or self-escalate. At Enhanced (L3), a grant that widens access needs a second authorisation.                                                      |
| Start applications      | Instance `EDITOR` plus a data-use grant at Controlled (L1). At Locked and Enhanced, researchers run `BATCH_RESEARCHER` jobs instead.                             | Administration confers no content access. A command run (a one-off, non-interactive command whose output and exit status are kept in a run record) also needs a data-use grant. Multi-factor sign-in is required at Controlled and above. Guests sign in through federation or an invited account with MFA. Personal API keys are refused on TRE routes unless minted from an MFA sign-in, and such keys live at most 12 hours. A federated sign-in without an MFA assertion is stepped up to platform MFA or refused. At Locked (L2) and Enhanced (L3), there are no interactive researcher sessions.                                                                                                    |
| Request import          | A project member or agent at Controlled (L1). A project member, including `BATCH_RESEARCHER`, at Locked and Enhanced. Imports wait for the project to be `active`.                                                              | The requester cannot decide their own import. The source lands in a per-request quarantine, and checks run before approval. A dataset space's data steward submits its imports and is never the custodian who decides them.                                                                                                                                                                             |
| Approve import          | A data custodian (`CUSTODIAN`) who did not request the import.                                                                       | A failed or missing required check blocks approval. At Locked (L2), a dataset new to the project also needs the project's data owner's new-dataset admission before its first mount. At Enhanced (L3), the custodian and the admitting data owner are two different people. The custodian is never the data steward who submitted the import.                     |
| View quarantined files  | A data custodian (`CUSTODIAN`) reviewing an import, under review access. No data-use grant is needed. | At Controlled (L1), read-only in the quarantine viewer. At Locked (L2) and Enhanced (L3), only inside a contained review session. No copy-out, and every open is recorded. Project compute cannot reach quarantine. |
| Submit output           | A project member or agent at Controlled (L1). `BATCH_RESEARCHER` at Locked and Enhanced, staging selected files from a job's output area after promoting outputs by name into project files.                                                                             | The platform freezes a manifest with checksums and a coverage report of everything staged, and runs the checks. Submitting does not release an output. When the space's output-name anonymisation flag is on (the default at Locked and Enhanced), outputs carry platform-assigned anonymised names until release.                                                                               |
| Check output            | An assigned, eligible, independent checker, with review access only. No data-use grant is needed.                                                                                          | A checker cannot review their own request or an agent output they sponsor. One checker at Controlled (L1). Two independent checkers at Locked (L2) and Enhanced (L3), and both must approve.                                                     |
| Authorise release       | A current source approval by the data owner, matching the exact request fingerprint, and then release by that owner or a release delegate. | A checker decision never mints a link. A checker may release at Controlled (L1) only as a data-owner-backed release delegate who did not give source approval. At Locked (L2) and Enhanced (L3), neither checker releases. The requester never releases. |
| Change protection level | A request from the project owner, project manager, data owner, custodian or organisation manager, decided by an independent project approver. A platform operator may create an emergency raise instead, which a distinct, named second approver confirms. An emergency raise goes only from Open (L0) to Controlled (L1), for a space with a project record, or from Controlled (L1) to Locked (L2), on the same cluster class. It never targets Enhanced and lasts 72 hours. | Re-attestation, a security decision and a review of standing export arrangements come first. An emergency raise is refused on a draft project and freezes existing content as unattested until a custodian attests it or it is deleted. Raising to Enhanced (L3) is a governed migration to a dedicated deployment. A move down needs a new space and a governed migration. There is no in-place downgrade.                                                                                                    |
| Enable resources        | Resource-pool `MANAGER`, for the pool's resources, its budgets and limits for its space mappings, and its node pools. | Enables approved sizes and GPU pools. GPU pools are approved per space. Resource changes give no data access. At Enhanced (L3), the holder is not the project owner or manager.                                                                  |
| View effective access   | A roster-view grant (`ROSTER_VIEW`), an organisation manager, an auditor (`AUDITOR`), the break-glass reviewer (`BREAK_GLASS_REVIEWER`) or, at Controlled (L1) and above, a live space TRE role, within scope.                     | Shows each role and grant with its origin and, where recorded, its expiry, plus a residual projection of live sessions, credentials and pending grants. Each source is complete or marked unreadable. The view is evidence, not proof that access ended. It gives no access to project content. |
| Close project           | A `CLOSEOUT_EXECUTOR` executes it. A project writer requests it and records the disposition of each plane and the key disposition. An independent project approver approves it. | The approver is a live `PROJECT_OWNER`, an `ORG_OVERSIGHT` holder or an organisation manager, never the proposer, requester or submitter, nor anyone the proposer, requester or submitter nominated. The custodian and the platform operator sign each plane's row and the key disposition before approval. Where the organisation has a space at Controlled (L1) or above, an `ORG_OVERSIGHT` holder holds no organisation manager role in that organisation. The executor cannot be the decider, and the delete actor cannot be the decider. At Locked (L2) and Enhanced (L3), owner and data-owner dispositions are also recorded, and a legal disposition where policy requires one. At Enhanced, approval needs a second authorisation. |


Three notes apply to the role matrix:

- At Locked (L2) or Enhanced (L3), researchers have no interactive instance role. They submit batch jobs against approved data.  
- At Open (L0), a space administrator inherits editor rights on every instance. At Controlled (L1) and above, the space administrator row carries no authority.  
- Effective-access visibility has its own scope. The holder is one of the readers in the effective-access row above (06 §6.1). At Open (L0), a space administrator also reads it.

## Set up a project

As a project owner or project manager, follow this fixed order to set up a project. Protected work starts only after the required approvals are recorded. Pre-activation acts (create an empty instance, send invitations, assign checkers and map resources) are allowed while the project is `draft` or `submitted`. Mounts, data-use grants, sessions, runs, jobs and imports wait for `active` (06 §7.2).

1. **Request the project.** The project owner states the purpose, datasets, protection level and the people involved.  
2. **Record the approvals.** The controller representative agrees the project's access to each dataset. This is a recorded decision bound to the dataset, the project and the purpose. The information asset owner sets the dataset's conditions before the first mount; "no conditions" is an explicit recorded choice. Both are recorded governance duties, nominated by an organisation manager and accepted by the holder. The information asset owner is not necessarily the data owner, who holds release authority. Your organisation's legal or ethics review applies where its policy requires one.  
3. **Create the space.** An authorised person creates a protected project space at the chosen level. Creating the space gives that person no project-data access and no governance assignment.  
4. **Create instances.** A `WORKSPACE_LIFECYCLE` holder creates one instance per person for individual work. At Enhanced (L3) this holder is neither the project owner nor the project manager. Create a shared instance for approved people who work on the same data, and only where each of them holds a live grant for every dataset mounted in it.  
5. **Invite people and map roles.** A person with `MEMBERSHIP_ADMIN` sends each identity-bound invitation. Access starts only after the person accepts and every required decision is recorded. The grant's expiry is recorded separately. Grants stay pending until the project is `active`.  
6. **Assign checkers.** Assign qualified, independent checkers for each output path. A guest may be assigned as a checker, with review access only (06 §3). The assigner holds no `EDITOR` or `BATCH_RESEARCHER` role in the space, except through the small-team route. Controlled (L1) needs at least one. Locked (L2) or Enhanced (L3) needs two. Checker assignment is allowed before activation. The minimum people per level are in 06 §7.7, the small-team route is described above, and an organisation may pool checkers across its projects.  
7. **Enable resources.** Map resources. The budget mapping is a recorded two-decision act: a project-side resource decision and a pool-side funding decision. It sits outside the seven governance gates and is allowed before activation. Resource-pool managers enable the sizes the project needs and approve its GPU pools.  
8. **Verify access.** Open the effective-access view and compare it with the approvals. Fix any gap before anyone uses protected data.

Nuvolos records these decisions. It does not create legal authority for them.

**Activation.** The platform activates a project only when the purpose is non-empty, a live project owner is recorded, an effective, unexpired agreement version exists, the approved dataset versions the project uses are published in dataset spaces, at Locked and above the project's data owner has admitted each dataset new to the project, and an independent readiness decision approves. The platform does not read or enforce the agreement's terms, and any recorded change reopens review. The approver is an independent project approver: a live project owner, an `ORG_OVERSIGHT` holder or an organisation manager. Whoever approves is never the proposer, requester or submitter, nor anyone the proposer, requester or submitter nominated. Nominated means a direct nomination or a grant that is still live, and an agent's sponsor counts as the requester when the agent requests. Where an organisation has a space at Controlled or above, a person who holds `ORG_OVERSIGHT` in it holds no organisation manager role there, and two organisation managers acting together cannot give an `ORG_OVERSIGHT` approval.

### Small-team route

A team too small for the separation rules can use the small-team route. It is available at Controlled (L1) and Locked (L2), never at Enhanced (L3). It allows three merges, each set as a named flag when the project is created: the organisation manager acts as custodian; a sole project owner who is also a researcher approves their own data-use grant; and a holder of `EDITOR` or `BATCH_RESEARCHER` in the space assigns checkers. No flag merges a requester with the checker of the same request, a close-out decider with the executor or delete actor, or a tenant role with a platform operator. The flags cannot be changed or removed. The project record, its verdict page, its decision receipts and its close-out record show which merges were used, and the small-team mark is permanent: the platform never lifts it.

Outside the project, every project also needs a controller representative and an information asset owner (one person may hold both, but not the project's data owner, who admits datasets), a data steward for imports, and an organisation manager who holds none of the project's roles, with a separate `ORG_OVERSIGHT` holder. Legal and ethics checkpoints follow your organisation's or project's policy. The data controller's legal authority and the asset owner's authority are outside the platform: the record captures the decision, not proof of that authority. The controller representative, information asset owner, custodian and data steward duties may be held by a guest (06 §3).

### Choose per-person or shared instances

A per-person instance suits one researcher's individual analysis. A shared instance suits several approved people who work on the same data, each with a live grant for every dataset mounted in it. Each editor signs in with their own login.

| Pattern             | Use it when                                   | Created by                                             | Who holds the editor role                  |
| :------------------ | :-------------------------------------------- | :----------------------------------------------------- | :----------------------------------------- |
| Per-person instance | One researcher needs their own analysis       | Workspace lifecycle grant (`WORKSPACE_LIFECYCLE`), for a named researcher | That researcher, after required approval   |
| Shared instance     | Several approved people work on the same data, each with a live grant for every dataset mounted | Workspace lifecycle grant (`WORKSPACE_LIFECYCLE`)      | Each approved person, with their own login |

Keep one protected space per project. Where the permitted data differs between people, use separate project spaces: one space never mixes people who hold grants for different datasets. An instance organises work. It is not a separate security boundary.

### Invite people and map roles

A membership administrator holds the `MEMBERSHIP_ADMIN` grant at the exact space; a workspace administrator holds `WORKSPACE_LIFECYCLE`. A project manager may hold either grant if separately granted. Anyone who holds `EDITOR` or `BATCH_RESEARCHER` in the space does not assign checkers, except through the small-team route. Holding it gives no data access. The grant records its scope and its start and end times, and it stops authorising when the end time passes. An invitation is not a grant. The intended person must accept, and all required project and dataset decisions must be in place. An organisation manager invites a guest by name for a named role or duty, and every record and roster marks the guest as a guest (06 §3).

| Person                                     | Role to give                                                                                            | Note                                                                                      |
| :----------------------------------------- | :------------------------------------------------------------------------------------------------------ | :---------------------------------------------------------------------------------------- |
| Researcher at Controlled (L1)              | Instance editor, plus a data-use grant, in their own or a shared instance                                                      | Only editors run applications and change files.                                           |
| Researcher at Locked (L2) or Enhanced (L3) | `BATCH_RESEARCHER`, plus a data-use grant                                                                            | Submit batch jobs instead.                                                                |
| Data custodian                             | `CUSTODIAN` for import and version decisions; no instance role                                    | Custody does not grant researcher access.                                                 |
| Output checker                             | Review access only, with no data-use grant                                                                                        | At Locked or Enhanced, the checker uses a contained reviewer session.                     |
| Project manager                            | `PROJECT_MANAGER`, plus only the separately granted membership, lifecycle or resource grants | Management gives no instance-data access. Any researcher access is separately authorised. |

To invite a researcher to a per-person instance:

1. A workspace administrator creates the empty instance for the named researcher.  
2. A membership administrator sends an identity-bound invitation: an editor role at Controlled (L1), or `BATCH_RESEARCHER` at Locked (L2) and Enhanced (L3). The invitation has its own expiry. The grant's scope and expiry are recorded separately.  
3. The named researcher accepts. The controller representative's agreement is in place, the project owner has approved the person for a data-use grant, and the grant is issued only once the project is `active` and every training or eligibility condition is met.  
4. An authorised person checks the effective-access view. They confirm the active role and data-use grant, and their origin, scope and conditions.

### Invitation lifecycle

An invitation moves through the states below. Only the grant active state gives access. Only someone who could grant an invitation's roles can revoke or resend it.

| State        | Meaning                                                                                                                                               | Next states                    |
| :----------- | :---------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------- |
| Created      | The invitation exists with its role and validity. It has not been sent. At TRE levels it accepts once, by the named identity.                                                    | Sent, Send failed              |
| Sent         | The invitation reached the recipient. It is not a grant.                                                                                              | Accepting, Revoked, Expired    |
| Send failed  | The invitation did not reach the recipient. It grants nothing.                                                                                        | None. Create a new invitation. |
| Accepting    | The acceptance is recorded in a response row. At TRE levels there is one accept, by the named identity.                                                                   | Grant active, Revoked, Expired |
| Grant active | The named recipient accepted. All required decisions and grant conditions are in place. The origin shows as explicit.                                 | Revoked, Expired               |
| Expired      | The invitation expiry stops further acceptance. A grant expires separately, at its recorded end time.                                                 | None                           |
| Revoked      | A person who could grant the invitation's roles revoked the invitation or grant, and recorded a reason. Revoking an invitation alone does not undo an active grant. | None                           |

In TRE projects, revoking an instance role stops that person's running applications and schedules cleanup of their home folder. The cleanup does not run while a preservation hold applies. A shared-mode home folder is never cleaned up on revocation.

A researcher can request a role, then track or withdraw a pending request. Who reviews a request depends on its path. The requester cannot approve their own request.

### Limits

- In the ordinary product, invitation acceptance warns on an email mismatch. It does not refuse the acceptance. TRE levels bind acceptance to the named identity, with one accept.

## Run the project day to day

### Review access

As a project owner or project manager, review access at the intervals your policy sets. Guests who hold a duty in the project are included in each review, as guests. The effective-access view shows who can reach the project, each dataset and each instance. It shows the recorded grants, the origin of each grant and (where recorded) expiry, plus a residual projection of live sessions, credentials and pending grants. The view is metadata only, and it is complete per source. A source that cannot be read is marked as unreadable and is never presented as complete.

| Origin    | What it means                                                                 | How you act on it                                                                                                          |
| :-------- | :---------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------- |
| Explicit  | A direct grant to the person on an instance or space                          | Change or revoke it on the member list.                                                                                    |
| Derived   | Access that follows from another permitted assignment                         | Review and change its source. At Controlled (L1) and above, administration does not derive editor access.                     |
| Automatic | Access created by a permitted automatic assignment                            | Check its source and resulting effect. Automatic hand-out applies only at Open. Protected spaces do not create broad administrator or content grants automatically. |
| Approval  | A recorded project or dataset decision required for a separately scoped grant | Confirm the decision still stands. Approval alone is not a platform grant.                                                 |
| Unknown   | The platform cannot compute the origin                                        | Investigate before you sign off the review.                                                                                |

Follow this procedure for each review:

1. Open the effective-access view for the project.  
2. Review administrative grants and every separate content grant. An administrative assignment does not itself count as instance editor.  
3. Read the origin of each row. Check derived and automatic rows closely, because reviewers often miss them.  
4. Confirm that each person still needs their access. Change or revoke it at its source.  
5. After each revocation, reopen the view and check dependent and independent grants, application sessions and credentials; record any remaining access and its basis.  
6. Check that dependent applications and sessions have stopped or been invalidated where required; account separately for any independent grant that remains.  
7. Record the outcome for each person as confirmed, narrowed or allowed to expire.  
8. If you cannot confirm that access has ended, report it as an incident. An organisation manager or the `BREAK_GLASS_REVIEWER` declares the incident.

### Suspension and the freeze

A failed access review suspends the project automatically, as do an expired or terminated agreement, an incident declared by an organisation manager or the `BREAK_GLASS_REVIEWER`, loss of the project's resource-pool mapping, a protective freeze, and an emergency level raise that is not confirmed within 72 hours. Stale evidence never suspends a project, and neither does a budget stop.

While a project is suspended, it is frozen: no protected action starts, running sessions, runs and jobs are stopped, and live delivery links are revoked. A preservation hold keeps logs, home folders and records, and nothing is cleaned up or deleted while it lasts. The output long-stop, the release window, the re-issue window and the import request expiry pause. The link ceiling does not pause, so an output whose ceiling passed during a suspension needs a new request after resume. Reviews already in progress may finish, but nothing is promoted or released.

A protective freeze lifts by itself after 24 hours unless the tenant declares an incident. Every other suspension ends only when an independent project approver records a resume decision, and only when the reason for it is cleared:

| Suspended because | Before resume |
| :--- | :--- |
| Agreement expired or terminated | An effective agreement version is recorded. |
| Access review failed | A new access review has passed. |
| Incident declared | The incident is closed by whoever declared it, or by another `BREAK_GLASS_REVIEWER` or organisation manager. |
| Resource-pool mapping lost | The resource-pool mapping is restored. |
| Emergency raise not confirmed | The ordinary level decision is taken. It can be taken while the project is suspended. |

In L0, space member list shows direct members and their instance roles. The instance view adds inherited rows. The two can disagree. Membership history shows who created each space or instance, when each person joined, and who invited them. TRE effective-access view reconciles origins. Neither list is complete on its own.

### Limits

- The review is only as complete as the view. Where Nuvolos cannot compute an origin, it shows the row as unknown rather than guessing. A source that cannot be read is marked as unreadable; the view does not by itself prove that access has ended.

### Approve a software request

At Controlled (L1) and above, a software or image request needs two decisions:

1. The project manager or project owner confirms the research need.
2. The organisation's image manager approves the security risk.

Neither decider is the requester, and an agent never decides. A platform operator may add a recommendation to the request. A platform operator decides a request only at Open (L0). At Locked (L2) and Enhanced (L3), an approved image joins the approved, pinned list.

### Environments at Controlled

Software environments are not built on the network at Controlled (L1), and you cannot install packages from the internet or build an environment interactively there. An environment is built and checked in Open, and it enters Controlled as an image through the software and image route. The image manager makes the security decision at Controlled.

## Resources and budgets

Budgets are financial limits, and a budget is a hard cap. When a budget is reached, work stops and new work is refused: every write, application run, job run and anything else that reads or writes project data stops, and nothing is deleted. A budget stop never suspends the project. Warnings are given before the cap is reached. An allowance shown to a project is a hard limit on pay-as-you-go costs. Budgets do not reserve capacity. 

Accounts and wallets hold the budgets, accounts are cost centres, wallets are specialised resource budgets within accounts. Resources mapped to an account/wallet charge their usage against them. A project is not a budget object. It draws on the accounts/wallets mapped to its space.

| Role                    | Can do                                                                                                                                                       | Cannot do                                                                                                 |
| :---------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------- |
| Account manager  | Fund and administer the billing account or wallet. Transfer credits between eligible accounts/wallets they manage. Link resource accounts. | Change a project mapping alone, without project-side authority. Read protected data because they fund it. |
| Resource-pool manager   | Set budgets and limits for the pool and its space mappings. Enable approved elastic sizes and GPU pools. Manage quotas within the project's authorised envelope. Read usage and personnel reports for the pools they cover.                                                     | Change cluster placement, capacity or security boundaries, or gain project-data access. Set the ceiling for model providers and egress destinations, which the `ORG_OVERSIGHT` duty holder sets. Where the organisation has a space at Controlled or above, that holder holds no organisation manager role.                   |
| Project manager         | Request resource and quota changes. Resource-pool managers make the changes.                                    | Approve their own request.                                                                                |
| Project owner           | Propose the resource envelope and funding route.                                                                                                             | Approve their own governed requests.                                                                      |
| Instance editor         | Use enabled sizes. In research spaces, change an application's size within the included range.                                                               | Cannot enable account sizes or turn on pay-as-you-go for the space.                                       |
| Platform operator | Provision capacity and change clusters, node pools and dedicated deployments, as the deployment agreement assigns to the hosting operator.                                                        | Read protected data outside break-glass or a privileged-access grant. Take any tenant governance decision.                                                                  |

The mapping rules are these:

- A resource type cannot be split across multiple accounts/wallets inside one space.  
- A resource type is mapped space by space. It is not mapped for the whole organisation.  
- A mapping is not retroactive. Historical usage is not moved to a new account/wallet.  
- Mapping a space to an account/wallet is a recorded two-decision act at every level: a project-side decision for resources, and a pool-side decision for funding. It sits outside the seven governance gates. One person may hold both only where separation rules permit.

**Size and GPU enablement.** Resource-pool managers enable the sizes that the pool offers, and pay-as-you-go is switched on for the space by the project owner. GPU pools are approved per space, and a request for a GPU pool the space is not approved for is refused at start. A node pool disabled for a subtree is refused at start and is absent from the size list, so a person never sees a size they cannot start. Usage and personnel reports go only to managers of the pools they cover.

### Example: enable a GPU size for a project space

1. The resource-pool manager enables the node pool that provides GPUs for the pool, and approves that GPU pool for the project's space. The platform refuses at start any GPU pool the space is not approved for.  
2. The budget is mapped after the project-side resource decision and the pool-side funding decision are recorded.  
3. The resource-pool manager enables the approved GPU size, and the project owner switches on pay-as-you-go for the space.
4. An editor selects the GPU size and starts an application. The run is charged while it runs.  
5. Check the resource monitoring view. It should show the usage against the budget.

Enabling a resource never widens anyone's data access.

### Limits

- Cost controls are not access controls. Enabling resources changes what can run and what can be spent. It does not change who can see which data.  
- GPU pools are approved per space. An editor can select only the sizes and GPU pools enabled for the space. Cost control is the account setting, the space pay-as-you-go setting and the node-pool owner or subtree override.
- You cannot provision new capacity or change cluster placement yourself. The hosting operator named in your deployment agreement does this. The table Roles by deployment model in 04 shows each party's role for each deployment model.

## Change a project's level

Open (L0) is ordinary Nuvolos and is not a trusted research environment. A project moves to a higher level through re-approval. The level never goes down in place. A move to a lower level uses a new space.

| Direction                                           | What happens                                                                                                                             | Who acts                                                                                                                                                  |
| :-------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Up, for example from Controlled (L1) to Locked (L2) | Affected approvals are reviewed again. Access and data are re-attested, and security is decided. Standing export arrangements are reviewed, and each is re-approved under the new level or ends. The effect of a raise on each object is in 06 §7.6. The new level applies to every instance, workload and data path. Raising to Enhanced (L3) is a governed migration to a dedicated deployment. | A project owner, project manager, data owner, custodian or organisation manager requests. An independent project approver decides: a live project owner, an `ORG_OVERSIGHT` holder or an organisation manager. Whoever decides is never the proposer, requester or submitter, nor anyone the proposer, requester or submitter nominated. Where the organisation has a space at Controlled (L1) or above, the `ORG_OVERSIGHT` holder holds no organisation manager role in that organisation. A `WORKSPACE_LIFECYCLE` holder cannot decide it. The controller representative's agreement and the information asset owner's conditions are recorded as governance duties; legal authority comes from your organisation. |
| Down                                                | The level never goes down in place. A new space at the lower level receives only approved material, moved through the airlocks.          | The project owner requests. Each item moves under its own approval.                                                                                       |

**Deciding a raise.** A raise needs the project to be `active`, except that the confirming decision for an emergency raise can be taken while the project is `suspended`. An emergency raise is refused on a draft project, and it freezes existing content as unattested, with no reads or mounts, until a custodian attests it through an in-place import or the content is deleted. An ordinary raise names the existing content in its re-attestation. The independent project approver decides only after three things are recorded: a re-attestation of the access and data affected, naming the access and data attested; a security decision and its reference; and a review of standing export arrangements. Each standing export arrangement (any approval that lets content leave without a new decision: egress-ledger entries, model-provider entries and live delivery links) is re-approved under the new level or ends. The controller representative's agreement and the information asset owner's conditions are recorded as governance duties. Legal authority still comes from your organisation, and the record does not prove it.

**Emergency raise.** A platform operator creates an emergency raise, which goes only from Open (L0) to Controlled (L1), for a space that has a project record, or from Controlled (L1) to Locked (L2), on the same cluster class. It is never used for Enhanced (L3), which needs a migration. A distinct, named second approver confirms it on the same guarded route, and the tenant is notified. It lasts 72 hours. If no ordinary level decision confirms it by then, the level holds and the project suspends. The confirming ordinary level decision can be taken while the project is `suspended`.

To move a project up:

1. A requester from the list above requests the higher level and states the purpose.  
2. Identify every approval that the change affects. A material change to a component that the evidence record lists as relevant to a control makes that class's sign-off stale and starts a 7-day re-sign window, during which work continues. Feeds with their own freshness evidence, such as malware signatures, are not material changes.  
3. Record the re-attestation, naming the access, data and existing content attested. The controller representative's agreement and the information asset owner's conditions are recorded as governance duties.
4. Record the security decision and its reference.
5. Review standing export arrangements, re-approving each under the new level or ending it. The independent project approver then decides the raise. For Enhanced (L3), the raise is a governed migration to a dedicated deployment.
6. The new level applies to every instance, workload and data path in the space.  
7. Review access against the new level. At Locked (L2), researchers have no interactive researcher session and submit batch jobs.

To move material down:

1. Create a new space at the lower level.  
2. List the approved material to move.  
3. Transfer each item from the output airlock of the source space. The recipient is the new space's import quarantine, never a person's device, and the import is decided there. The statistical exception applies to the transfer as it does to any release. A custodian who did not request the import decides it in the destination's quarantine.  
4. Close out the old space when its material is resolved.

### Limits

- Nuvolos does not lower a level in place. A downgrade always needs a new space and a governed migration, which uses the space-to-space route. Each item leaves through the source space's output airlock under the same release rules, including the statistical exception. Moving a dataset space to an Enhanced deployment uses a separate migration procedure, not the level-raise route.

## As a data custodian: approve an import

You decide each import request. The platform copies the source into a quarantine for that request and runs the configured checks on the quarantined bytes. A failed or missing required check blocks approval. Approving the request publishes an immutable dataset version. You cannot decide a request you made or one the dataset's data steward submitted, and no agent or machine identity can decide one.

### What you see in the request

Each request shows the items below.

| Item      | What it shows                                                                      |
| :-------- | :---------------------------------------------------------------------------------- |
| Request   | Request label, source, bytes, purpose, state, requester and decision note |
| Source    | A platform snapshot, an upload, a URL or an object-store location. A snapshot of another space at Controlled or above can be imported only after that space has released it through its output airlock.                   |
| Checks    | One result per configured check, with its status. A failed or missing required check blocks approval.     |
| Terms     | Licence, terms, intended use and destination version label                          |
| Decision  | The decision, with reasons. Approval needs an independent custodian and, where the level requires it and the dataset is new to the project, the data owner's new-dataset admission |
| Status    | `submitted`, `checking`, `in_review`, `approved`, `returned`, `rejected`, `published`, `held`, `withdrawn`, `expired`        |
| Version   | On approval, a new immutable dataset version bound to the source digest |

**Quarantined files.** You see the check results and the checksums, and you may open the quarantined files. At Controlled (L1), you open them read-only in the quarantine viewer. At Locked (L2) and Enhanced (L3), you open them only inside a contained review session, as checkers do. This is review access: it needs no data-use grant, gives no copy-out, and every open is recorded. Project compute still cannot reach quarantine.

### How the import airlock works

Each import request gets its own quarantine, where project compute cannot reach the staged files. The request records the intended use, any licence or terms, and the dataset name and version it becomes. An import request that is still undecided after 3 days by default expires. The clock pauses while the request is `held` or `returned`, and while its project is suspended. The tenant can configure 1 to 14 days. The import reaper purges the quarantine when the request reaches a terminal state.

Nuvolos ships a required baseline of import checks that nobody can weaken or bypass. The required import checks are:

- a malware scan;
- a file-type allow-list and integrity check (checksums, archive expansion and size limits);
- a record of the licence and terms;
- schema or metadata validation, where the dataset defines one.

The advisory import check is a direct-identifier (PII) scan. It becomes required only where the dataset's conditions make it so. Advisory checks inform the reviewer. The custodian can add dataset-specific import checks within the baseline. Any change to check configuration is a recorded configuration change. Each result is recorded against the request.

A required check that fails or cannot run blocks approval. The request is held with a reason, and no approval path exists around it. No statistical exception applies to imports. A check that is not configured, or that cannot inspect the item, is never counted as a pass. Once a custodian approves, the platform publishes the dataset version. The information asset owner's conditions must exist before the first mount, and a project mounts it read-only once the controller representative has agreed that project's access and the project is `active`. A change or revocation of conditions notifies the data owner and suspends dependent data-use grants until the controller representative agrees again, and freezes the project instances that mount the dataset until the custodian has reviewed them.

#### Decide the request

1. Open the request.  
2. Read the request. Confirm the purpose and the terms.  
3. Confirm the source named in the request and its digest.  
4. Review each configured check result. Note every item marked as not performed or not covered. Open the quarantined files where the results need it, as set out under What you see in the request.  
5. Check that you are not the requester, and not the data steward who submitted the import.  
6. Confirm that the version name is new.  
7. At Locked (L2) and Enhanced (L3), a dataset new to the project also needs the project's data owner's new-dataset admission before its first mount and before any data-use grant there. Publication is a separate event. At Enhanced (L3), the admitting data owner is a different person from you.  
8. Decide, and record your reasons in the decision note. The note is scanned before it is saved and is stored outside the audit record, which keeps only a reference and checksum, so do not paste data into it.

| Decision                  | Effect                                                                                                                |
| :------------------------ | :-------------------------------------------------------------------------------------------------------------------- |
| Approve                   | The request moves to `approved`, then `published`. It publishes one immutable dataset version bound to the source digest. Publication is a separate event from admission. At Locked and above, the project's data owner admits a dataset new to the project before its first mount there. |
| Return for changes        | The request moves to `returned`. The requester fixes it and resubmits.                                                        |
| Reject                    | The request moves to `rejected`. It closes with reasons. The request record is kept.                                                          |
| Withdraw (requester only) | The request moves to `withdrawn`. No version is created.                                                                            |

You hold the `CUSTODIAN` role in the space. An organisation manager grants it, and you accept it. It does not give researcher access, and it does not let you source-approve an export, agree access or set conditions.

### Versions

**Dataset versions.** Approval publishes one immutable dataset version. It is bound to the import request and the source digest, and it records the destination version label, the licence and terms, the approver and decision, and the date. Its identity fields are append-only. A later version of a dataset the project has already admitted needs no new admission, unless the information asset owner's conditions have changed since.

#### What a version contains

- Approval publishes a named, read-only version. Nuvolos refuses to publish a name that already exists as a version.
- The version record binds file bytes to checksums, table data to an immutable version identifier, and the source, request, approver, decision and date.  
- A version never changes. Correcting or extending data needs a new version and a new decision.  
- Project workloads read an approved version through a read-only mount or a versioned query path, once the controller representative has agreed the project's access and the project is `active`.  
- Your organisation's policy decides whether a superseded version is retired or kept. Nuvolos does not silently re-point a superseded version.  
- Before publication, any change to the source bytes or to the recorded licence and terms invalidates the approval and returns the material to the request stage. After publication a version never changes; a correction is a new version. A change to the information asset owner's conditions follows the conditions rule instead.

### Limits

- The import record is a starting point for provenance. Nuvolos does not track every later transformation of the data automatically.  
- A check that was not configured, or that cannot inspect the item, is never counted as a pass.  
- Nuvolos does not create your authority. Your organisation's agreements provide it.

## As an output checker

You decide whether an output may leave the project. Independence is a hard requirement. You decide only the exact bytes in front of you. You decide each output on its own frozen manifest.

### Independence and assignment

A person with `MEMBERSHIP_ADMIN` or an organisation manager assigns checkers and runs the queue, unless they hold `EDITOR` or `BATCH_RESEARCHER` in the space, which the small-team route can allow. An assigner never assigns themselves. Assignment never gives release authority, and it does not make an ineligible person eligible.

You cannot check an output if you are the requester, the run principal (the identity the run executes as), the agent principal (the agent's own identity), the agent's sponsor, or a service or machine identity. You must be a live human tenant member with an active space or organisation role. Nuvolos enforces these exclusions and records any refused attempt.

If you have a conflict of interest, declare it. Step aside where your organisation's rules require it. Nuvolos records who decided. It does not decide whether a conflict exists.

### What the checker screen shows

| Panel              | What it gives you                                                    | How to use it                                      |
| :----------------- | :------------------------------------------------------------------- | :------------------------------------------------- |
| Frozen manifest    | Every selected item with its checksum, written once at submission, and a coverage report of everything staged for the request. | Confirm the selection and look for a declared coverage gap. |
| Check results      | The status of each configured check, and a bounded inline preview. For a job output, the job's disclosure report: pass or fail for each required check, without content. | Read each result as evidence. A required check that failed or did not run blocks release. |
| Release comparison | The project's cumulative release history                | Look for differencing across releases.             |
| Staged content     | The exact bytes listed in the manifest, viewed read-only and inline behind the sidecar with the same controls, and hash-verified; no download | Review them against the disclosure policy.         |

The manifest is the requester's selected set. The coverage report lists everything staged for the request, so a file that was staged but not selected is visible there, and it is not released. The request fingerprint is one digest over the manifest checksums, the declared recipient and destination, the recipient's phone number where a one-time code goes by text message, and the source dataset versions.

### Checking steps

1. Review the selected manifest and the coverage report. A staged file that was not selected never blocks release and is never released. A coverage gap blocks release: a selected item that the coverage report does not cover.
2. Read the check results as evidence. "Check not performed" is never a pass. A required check that failed or did not run blocks release.  
3. Review the content against the project's disclosure policy. For code and notebooks, also look for embedded data and credentials.  
4. Compare the output with earlier releases. Several releases together can reveal values that each release suppresses alone.  
5. Treat trained models with care. They are not released by default. They leave only where the data owner's uninspectable-output policy affirmatively allows it.  
6. If you cannot inspect an output meaningfully, and the uninspectable-output policy does not permit its release, the output stays inside the project.  
7. Decide, and record your reasons in the decision note. The note is scanned before it is saved and is stored outside the audit record, which keeps only a reference and checksum, so do not paste data into it.

### Required output checks

Nuvolos ships a required baseline for output requests, and nobody can weaken it. The required output checks are:

- manifest integrity (checksums);
- a file-type allow-list. Anything else falls under the uninspectable-output policy, which the data owner sets for the project;
- a malware scan;
- a secret and credential scan;
- statistical disclosure control on tabular outputs: a minimum cell threshold, plus dominance and differencing checks against earlier releases;
- notebooks must have cleared outputs.

The data owner sets the disclosure thresholds. The default and the floor is 10: a threshold can be raised, never lowered. The data owner can also add extra output checks for the project. Model weights and fitted model objects are flagged and stay inside unless the data owner's uninspectable-output policy allows them.

A required check that did not run puts the request in `held` and blocks it. A failed malware, secret, integrity or file-type check also puts it in `held`, and these have no exception. A failed statistical rule (threshold, dominance or differencing) moves the request to `in_review`, flagged "statistical check failed: exception required". It passes only on your recorded rationale and the data owner's approval for that request, and release stays blocked until both are recorded. A held request returns to `checking` once the check is rerun or the problem is fixed, or you can return it to the requester. A check that did not run never passes. Checks never approve a request. A person decides.

### Other checks you may be assigned

Checkers are assigned by request kind. Besides output requests, you may be assigned to these:

- **Job output** (`job_output`): results a person or agent has staged to leave the project. `BATCH_RESEARCHER` promotes outputs by name into project files first, without reading them. When the space's output-name anonymisation flag is on, the names are platform-assigned and anonymised until release. They follow the output airlock. Each job writes a disclosure report, which is a field of the run record and is keyed by those names: per output, pass or fail for each required check, without content. Output sizes, exit state, check outcomes and, where the flag is off, output names reach the researcher before release. These are residual channels (07 §7.5).
- **Job input** (`job_input`): at Locked and Enhanced, the whole input and image a job uses. You approve a byte-for-byte copy. Code travels in the `job_input` request through a per-request quarantine and the job-input checks; the researcher has no other way to bring code in. Any change invalidates the approval. A rerun or retry resumes from checkpoints only under the same approved input and image digest. The required checks are: the image is on the approved, pinned list; the input bytes match the snapshotted selection; the submitted code passes a malware scan; and declared packages are approved versions. You cannot be the requester, the sponsor or the job runner.
- **Secret** (`secret`): a secret a job needs. At Open and Controlled, an assigned `secret` checker approves it before the job is submitted; at Locked and above, the approval runs through the `secret_request` airlock. You never created or last edited the secret, and you never run the job. The required checks are: the secret's destination is in the project's egress ledger (Controlled) or is an internal platform service (Locked and above); an expiry is set; and the secret is bound to one project. Approval activates the grant and mints no link.
- **Job log** (`job_log`): approved ranges of job process output that leave through the `job_log` airlock at Controlled and above. The required checks are a secret and credential scan, and range and size limits. A direct-identifier scan is advisory. At Locked and above, `job_log` is the only debug channel. Dry runs on synthetic data are available at Open or Controlled. Platform status lines are always visible to job members: project members who hold the instance role for the job and, at Locked and above, the space's `BATCH_RESEARCHER` holders.

### Request states

An output request moves from `submitted` to `checking`, then `in_review`, then `approved`, `returned` or `rejected`. An approved request moves to `released`, then `delivered`. The side states are `held` (a required check did not run, or a malware, secret, integrity or file-type check failed), `withdrawn` and `expired`. A failed statistical check moves the request to `in_review`, flagged "statistical check failed: exception required". An undecided output request expires at its 30-day long-stop, and the long-stop keeps running while the request is held. The long-stop, the release window and the re-issue window pause while the project is suspended; the link ceiling does not. An approved request that is not released within its 7-day release window moves to `expired`. A `held` request can be rerun, returned or withdrawn; it cannot be approved. At Locked (L2) and Enhanced (L3), a request stays `in_review` until both checkers have decided.

### Decisions and reasons

| Decision           | Effect on the request                                       | Effect on release                                     |
| :----------------- | :---------------------------------------------------------- | :---------------------------------------------------- |
| Approve            | The request moves to `approved`. The exact frozen content may go to an authorised recipient. | Release is a separate act. It needs a current source approval by the data owner and no failed or missing required check, unless a failed statistical check carries its recorded exception. The data owner or a release delegate performs it. |
| Return for changes | The request moves to `returned`. It goes back to the requester with reasons.        | Nothing is released.                                  |
| Reject             | The request moves to `rejected`. It closes with reasons. The record is kept.        | Nothing is released.                                  |

Record reasons for every return and every rejection. Requesters see them. A refused export route also gives a reason and opens a submission prefilled with the refused items. Nuvolos records both the refusal and the submission.

### Controlled (L1) compared with Locked (L2) and Enhanced (L3)

|                      | Controlled (L1)                                                                         | Locked (L2) and Enhanced (L3)                                                         |
| :------------------- | :-------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------ |
| Checkers needed      | One qualified, independent checker                                                      | Two qualified, independent checkers, both approving |
| Your environment     | A read-only inline view of the staged content, rendered behind the sidecar with the same controls                                            | Contained reviewer session. You inspect the content and cannot download it. |
| Session controls     | The read-only inline view behind the sidecar, with the same controls and no download | The contained reviewer session, with paste-in blocked             |
| If checkers disagree | Not applicable. One checker decides.                                                    | Nothing is released. A disagreement returns or rejects the request. |
| Release authority    | A current source approval by the data owner, matching the exact request fingerprint. Release is performed by that owner or a release delegate. A checker may release only as such a data-owner-backed delegate who did not give source approval. The checker's decision never mints a link. | The approving data owner or a `RELEASE_AUTHORITY` holder. Neither checker releases. |

### Two checkers at Locked (L2) or Enhanced (L3)

Locked or Enhanced needs two checkers, and both must approve. A single approval releases nothing.

1. Each checker reviews the frozen manifest and decides.  
2. If both approve, the output can move to release. The data owner or a release delegate releases it. Neither checker releases.  
3. If the checkers disagree, nothing is released. A disagreement returns or rejects the request.

### Release and delivery

The release rules are set out in 06 §6.3.

- Release is a separate act after the checker's decision. It needs a current source approval by the data owner, matching the request fingerprint. That owner or a release delegate performs the release, which mints the recipient-bound link. The checker's decision never mints a link. At Locked (L2) and Enhanced (L3), neither checker can release.
- Approved content goes only to a single-use, recipient-bound delivery link for an authorised recipient. External recipients receive the link by email and redeem it with a one-time code, which is checked before the link is claimed. At Controlled (L1) the code goes by email. At Locked (L2) and Enhanced (L3) it goes by text message by default, to a phone number recorded in the request. That number is part of the request fingerprint, so a changed number needs a new source approval. Internal recipients use their platform identity and need no one-time code. A delivery link is a single-use capability URL, hashed at rest and redacted from logs. No session or access token appears in a URL. The default lifetime is one hour, and no link is valid beyond the link ceiling of 30 days from submission. A release authority (the approving data owner or a `RELEASE_AUTHORITY` holder) can re-issue the link within 7 days of release, never beyond the link ceiling. Nuvolos issues no link to anyone else.  
- Any change to the bytes after approval invalidates the approval. The new content goes through checks and review again.  
- If a transfer fails or is interrupted, Nuvolos records it as not delivered. Partial bytes may already have reached the recipient. Reissuing the link is a new governed action for the same content and the same recipient.  
- Delivery evidence and a recipient receipt are recorded. Neither proves that a recipient deleted later copies.

### Limits

- At Controlled (L1), checkers review in the read-only inline view rendered behind the sidecar, with the same controls. The contained reviewer session is used at Locked (L2) and Enhanced (L3).  
- Differencing against earlier releases is part of the required disclosure check on tabular outputs. Your review still covers differencing across releases.  
- Trained models are not released by default. The data owner's uninspectable-output policy must affirmatively allow their release.  
- Nuvolos measures waiting times and shows them. It does not promise a turnaround time.

## Session controls at Controlled (L1)

At Controlled (L1), each interactive application runs in its own container. A remote-desktop sidecar renders the application and streams its screen to the user's browser over KasmVNC. The sidecar is a named, owned, unprivileged component in the same workload. It runs the application in an isolated browser or desktop session. A session starts only on a channel whose server-side controls are verified for the cluster class. A channel without server-side clipboard, transfer, download and print controls is not offered at Controlled (L1).

The app listens only inside the workload. The sidecar is the only part of the workload that can be reached. The direct address of the app is not exposed.

Copy-out from the session is always blocked, and this is not configurable. It is never bypassed. Paste-in follows the space policy: block, limit or allow. The default is `limit`, with a cap of 1 KiB per paste. A space may set `block`. `allow` still respects the deployment's byte cap. Every clipboard and transfer attempt, allowed or refused, is recorded by direction, size and outcome, never content.

| Control                                                    | Default                                                                                           |
| :--------------------------------------------------------- | :------------------------------------------------------------------------------------------------ |
| Copy-out from the application session to the user's device | Always blocked. This is not configurable. |
| Paste-in, into the session                                 | `limit`, capped at 1 KiB per paste. A space may set `block`. `allow` still respects the deployment's byte cap. |
| File transfer, in either direction                         | Governed only. Files enter and leave through the airlocks. Working-file upload at Controlled is a separate governed lane, set out below. |
| Working-file upload, Controlled only | Per-space policy `block`, `limit` or `allow` (default `limit`). `block` turns the lane off. `limit` applies the required checks (malware scan, file-type allow-list) and the 100 MiB per-file cap. `allow` applies the required checks and the deployment's maximum file size. The file-type allow-list admits common inspectable working formats (code, text, notebooks, tabular data, images and documents); anything else is refused and goes through the import airlock. Tabular files also need a direct-identifier scan and a declared purpose, and are capped at 10 MiB each under every policy. |
| Downloads and printing from the in-session browser         | Blocked                                                                                          |
| Direct address of the app                                  | Not exposed                                                                                       |

Every allowed and refused clipboard or transfer attempt is logged with direction, size and outcome, never content.

Working-file upload is a second inbound lane at Controlled only, not at Locked or Enhanced. Every upload passes the required automated checks, is recorded in the audit trail, and follows the space's policy. Tabular files also pass a direct-identifier scan and need a declared purpose. Uploaded files are project files, and reading them at Controlled needs an instance role and a data-use grant. Data that is a dataset still enters through the import airlock. On this lane that is your obligation, and detection backs it; the lane does not block it. Session logs are visible only inside the running session. Outside it, people see platform status lines only: start, stop, exit state and size. The channel register (07 §7.5) lists every governed route in and out.

At Locked (L2) and Enhanced (L3), there is no researcher session. Checkers review staged content in the contained reviewer session, which uses the same sidecar. Paste-in is blocked there. The governed route for output to leave is release through the output airlock.

### Network egress at Controlled (L1)

Egress is default deny. A session or job can reach DNS, the closed platform-API list named in the deployment agreement, the model gateway and the project's approved destinations, and nothing else. DNS answers only for egress-ledger destinations. Each approved destination and model provider is an entry in the project's egress ledger. Every entry needs approval from the data owner and the project owner, two different people, and also the information asset owner's conditions permitting it or the controller representative's recorded authorisation, given by a third person. The organisation's ceiling of allowed providers and destinations is set by the `ORG_OVERSIGHT` duty holder, not by the resource-pool manager. External model providers are off by default for any project that holds personal data. The project's "holds personal data" attribute is set by the controller representative at set-up and defaults to yes until it is set. Each entry has a reason and an expiry. At Locked (L2) and Enhanced (L3), there is no internet access and no model gateway. Jobs there use an internal-only resolver that refuses and logs external lookups, and reach only the closed platform-API list.

### Limits

- The sidecar controls clipboard and transfers on covered channels. It does not control pixels. Screenshots, screen recording, photographs, retyping and on-device text recognition remain possible. The residual channels and every other governed route are listed in the channel register (07 §7.5).  
- Streaming adds latency to interactive work.  
- Where the space allows paste-in, pasted content enters the project without an import check. Working-file uploads at Controlled pass the required checks but do not pass the import airlock.  
- An application that cannot run behind the sidecar is not offered at Controlled (L1).  
- DNS is limited by level. At Controlled (L1) the resolver answers only for egress-ledger destinations. At Locked (L2) and Enhanced (L3) it is internal-only and refuses and logs external lookups. Name resolution is not a residual channel.

## Handle refusals and escalations

Nuvolos refuses these routes: file download, download links, legacy public token routes (bearer-token download URLs that do not require a signed-in recipient), snapshot download, application export, image export, publish or distribute, and agent output promotion. The legacy token route is not the identity-bound airlock delivery link. No session or access token appears in a URL. Each refusal gives a reason. It also opens a submission prefilled with the refused items. Nuvolos records both the refusal and the submission.

Use this table when a request stops moving:

| Situation                     | What happens                                                                      | What you do                                                                 |
| :---------------------------- | :-------------------------------------------------------------------------------- | :-------------------------------------------------------------------------- |
| A checker is unavailable      | The request waits or escalates under policy. The output stays inside the project. | Assign another checker or escalate.                                         |
| A request is overdue          | It escalates or expires. Nothing is released automatically.                       | Escalate. Timeouts never release content.                                   |
| A check did not run           | The request is `held` and shows "check not performed". A required check that did not run blocks release.| Retry the check, or return or withdraw the request. A held request cannot be approved. Release stays blocked while a required check has not passed. |
| A statistical check fails | The request moves to `in_review`, flagged "statistical check failed: exception required". Release is blocked. | Record your rationale. The data owner approves the exception for this request, or you return or reject the request. |
| A delivery fails              | Nuvolos records it as not delivered.                                              | A release authority re-issues the link through the governed flow, within 7 days.                                 |
| A recipient is not authorised | No link is issued.                                                                | Confirm the recipient's authority under the data owner's policy.            |

## Close out a project

As a project writer (project owner or project manager), you request close-out. It ends access, disposes of each close-out plane under policy, and records what remains. The steps below are the sequence in 06 §7.4. Nuvolos never reports data as fully erased while a copy remains.

1. **Request.** A project writer requests close-out from `active` or `suspended`, also under an expired or terminated agreement. The project enters `closing`. Ordinary work is refused from then on, and a suspended project keeps its freeze. Submit anything the project still needs to release through the output airlock before you request close-out. A pending output request blocks the close-out request. Nothing bypasses the airlock, and a release during `closing` happens only under the wind-down condition.  
2. **Dispositions.** A project writer records one disposition for each of the eight close-out planes, and a key disposition, as shown below.  
3. **Signatures.** The custodian and the platform operator sign each disposition row and the key disposition, attesting the plan. Signing comes before approval, while both still hold their roles.  
4. **Approval.** An independent project approver approves or rejects, once all eight rows and the key disposition are present. At Enhanced (L3), a second authorisation by another independent project approver is also needed. The approval records the wind-down condition: the approved output requests, if any, not yet released when close-out was requested, which may still be released during `closing`. A wind-down release exists only when close-out was requested from `active`. A rejection returns the project to the state it was in before the request.  
5. **Execution.** The `CLOSEOUT_EXECUTOR`, a human who is not the decider, revokes access for everyone, including credentials, agent keys and data-bearing grants. Its own `CLOSEOUT_EXECUTOR` grant is the last revocation and survives until deletion. It stops sessions, runs and jobs in the space, and each stop must be observed, because revoking access alone does not stop batch jobs. It carries out each disposition. Where the organisation owns the external store or its keys, deletion of that copy is the organisation's action, and the record states this. A failed execution is recorded, the project stays in `closing`, and execution is retried.  
6. **Verification.** One check is recorded for each plane and each step. Reopen the effective-access view and confirm that no space-scoped rows remain. Organisation-scoped access that still reaches the space is listed for the organisation manager to resolve. If you cannot confirm this, report an incident.  
7. **Closed.** The project becomes `closed` when every check passes. Gather the decision records, the disposition of each plane and the residual windows.
8. **Deletion.** The executor deletes the closed space. The delete actor is never the close-out decider.

**Who decides.** A project writer requests close-out and records a disposition for every plane. An independent project approver approves the close-out. The approver is a live `PROJECT_OWNER`, an `ORG_OVERSIGHT` holder or an organisation manager, never the proposer, requester or submitter, nor anyone the proposer, requester or submitter nominated. A `CLOSEOUT_EXECUTOR` executes the close-out and never decides it, and the delete actor is never the decider. Approval is refused until all eight disposition rows exist. Close-out moves through `requested`, `approved`, `executing` and `executed`, or ends in `failed`. These are the close-out record's own states, held inside the project state `closing`. A failed attempt is recorded and may be retried. At Locked (L2) and Enhanced (L3), owner and data-owner dispositions are also recorded, and a legal disposition where policy requires one.

| Close-out plane                                                 | What to record                                                        | Residual                                                |
| :--------------------------------------------------------- | :-------------------------------------------------------------------- | :------------------------------------------------------ |
| Instance files (Workspace, Personal, Application and job output areas) | Deleted, archived, retained or not present                                         | Residual until the date recorded when archived or retained. |
| Tables                                                     | Deleted, archived, retained or not present, covering both the metadata and the table backend | Residual until the date recorded for the backend.       |
| Bulk storage shares                                        | Share disposition                                                     | Residual until the date recorded.                       |
| Snapshots                                                  | Deleted, archived, retained or not present                                                   | Residual until the date recorded.                       |
| Backups                                                    | Retention window                                                      | Residual until the date recorded at close-out.          |
| External-store registrations                               | Registration removed. The external copy is the organisation's.        | The organisation-held copy is outside platform control. |
| Logs                                                       | Deleted, archived, retained or not present                                         | Residual until the date recorded.                       |
| Staging                                                    | Deleted, archived, retained or not present                            | Residual until the date recorded when archived or retained. |

**The record.** The record holds exactly one disposition row for each plane: instance files, tables, bulk storage, snapshots, backups, external store, logs and staging. Each row is `deleted`, `archived`, `retained` or `not_present`; a retained or archived plane records `residual_until`, and an external-store row records the external copy. The custodian and the platform operator sign each row and the key disposition before approval. The key disposition states that backups expire on schedule, and at Enhanced (L3) backups have a per-project key. Approval requires all eight rows and the key disposition. The free-text declaration is only a note.

Retention periods come from your deployment's policy and data agreements. Nuvolos does not invent them. Audit retention is 1, 3 or 7 years by class, with a 1-year minimum. Other retention is set per deployment.

The record is evidence of process. Collect the decision records and the residual windows together. The audit trail can be exported to your own SIEM. The receiver checks that each chain head extends the last. Export continues when verification fails, and the failed range is flagged. It covers only events recorded since capture started, and it cannot rebuild earlier history.

### Limits

- Deleting a visible file does not prove that every copy is gone. Backups and provider-side copies persist until their documented expiry.  
- The delete dialog says the space is deleted from the platform, with backups and provider copies persisting until their documented expiry; it does not say "permanent".
- A file that disappears from the project view is not proof of deletion.

## A worked example: a university organisation

A university can use one organisation for its trusted research work. This works only if the institution can show that effective administrator access, derived and automatic rights included, is safe. It must also show that the data planes and the policy are safe. An organisation boundary alone does not prove a dedicated cluster. Otherwise, use separate organisations along real legal or operational boundaries.

The example below uses only generic roles and generic values.

- **Dataset spaces.** Each dataset sits in its own dataset space, a separate record and gate owned by its custodian, with the asset owner's conditions recorded. A named custodian manages it. Researchers hold no role there.  
- **Project spaces.** Each research project sits in its own protected space. The project owner signs only if the university has authorised them to do so. The owner then nominates a project manager.  
- **Manager access.** The project manager coordinates without data access. Membership, workspace or resource grants are separately granted as needed; any researcher access requires its own approval.  
- **Data into a project.** A data steward submits the import, the custodian decides it, and approving it publishes an immutable dataset version. The controller representative agrees the project's access, and at Locked and above the project's data owner admits the dataset. The project mounts the version read-only once it is `active`. A cross-space transfer uses the space-to-space route: the release from the source space's output airlock is delivered into the destination space's import quarantine, never a person's device. A viewer role is not a transfer.
- **Researchers.** Each Controlled (L1) researcher gets a per-person instance as editor. Approved collaborators share an instance. Each researcher holds a data-use grant. At Locked (L2) or Enhanced (L3), researchers hold `BATCH_RESEARCHER` and a data-use grant instead.  
- **Checkers.** Named, qualified checkers who are not on the project review outputs. Controlled (L1) needs one. Locked (L2) or Enhanced (L3) needs two. The minimum people per level, and the dataset-side duties, are in 06 §7.7. The small-team route is described under Small-team route. Checkers and custodians may be pooled across the organisation's projects.  
- **Budget.** A resource-pool manager allocates the project's budget. The budget is a hard cap: when it is reached, work stops, and budgets do not reserve capacity.  
- **Reviews and close-out.** Access is reviewed at the intervals your policy sets. The project is closed through one sequence, with a disposition recorded for each close-out plane.

### Setup sequence

1. Create a dataset space for each dataset, with its own record and gate owned by the custodian. Assign a named custodian and a named data steward. Give researchers no role in that space. Record the information asset owner's conditions, or an explicit "no conditions" choice, before the first mount.  
2. Record the controller representative's agreement for each dataset. Record the authority of the data agreement's signatory.  
3. Import each dataset through the import airlock, from a platform snapshot, an upload, a URL or an object-store location, submitted by the data steward. The custodian approves the version, and publication creates an immutable dataset version. At Locked and above, the project's data owner admits each dataset new to the project before its first mount. The conditions must already exist.
4. Confirm that the project owner holds the institution's authority to sign the project's data agreement, or name a signatory who does.  
5. Record the project request: purpose, people, datasets and protection level. Protected work waits for these approvals. Pre-activation acts may proceed before activation, and activation references dataset versions published in dataset spaces and, at Locked and above, the admissions for the datasets new to the project.  
6. An authorised person creates a protected project space without automatic project-data access.  
7. Nominate the project manager and separately grant only the required scoped grants after any required approvals and acceptance.  
8. Create one per-person instance for each Controlled (L1) researcher. Create a shared instance for approved collaborators, each with a live grant for every dataset mounted in it.  
9. Send each invitation with its role and an expiry: an editor role at Controlled (L1), or `BATCH_RESEARCHER` at Locked (L2) and Enhanced (L3). Confirm each acceptance. Grants stay pending until the project is `active`, then each data-use grant is issued once its conditions are met.  
10. Assign at least one named, qualified checker who is not on the project. At Locked (L2) or Enhanced (L3), assign two. The minimum people per level are in 06 §7.7, and the small-team route is described under Small-team route.  
11. Enable the sizes and GPU resources the project needs. Authorised project-side and pool-side decisions establish the budget mapping.  
12. Open the effective-access view and compare it with the approvals. Fix any gap before work starts.  
13. Set the review interval in your policy. Start work.

## Limits

- Role labels are not confidentiality guarantees. Check effective access and route enforcement, and do not rely on the viewer role as a read barrier. The observer role in a dataset space shows only the dataset's root README.  
- At Open (L0), a space administrator can read, change and act across all instances. TRE levels replace this default with separately granted, bounded grants.  
- Organisation managers hold no instance-content authority. Like anyone else, they read project content only with an instance role and a data-use grant; the effective-access view shows who holds both. Review access, which is recorded sight of content under review, is held only by an assigned checker, a job-input checker or a custodian reviewing a quarantine.  
- At L0, invitation acceptance warns on a named-email mismatch rather than refusing it. TRE levels require identity-bound acceptance, with one accept.  
- At Open (L0), revoking an organisation role does not remove space or instance roles it created automatically earlier. At Controlled (L1) and above, the platform lists every derived role and grant for an itemised decision.  
- Personal areas (home folders) are not captured in snapshots. A personal area is not a confidentiality boundary, and shared-mode home folders are shared across authorised users. A shared-mode home folder is never cleaned up on revocation. Check your deployment's snapshot coverage and restore behaviour before relying on a snapshot.
- Platform operators can technically reach project data, but they take no tenant governance decision and have no standing access. Each access runs as break-glass or as a privileged-access grant. It needs a ticket, a second approver, a scope and an expiry. The window is one hour at Open, Controlled and Locked, and 15 minutes at Enhanced. At Enhanced, the `BREAK_GLASS_REVIEWER` approves the access before it starts, except under the Enhanced emergency exception described in the break-glass section. Your tenant is notified, and the access is recorded.  
- The audit trail is tamper-evident, not tamper-proof. Daily verification detects any break in the hash chain. Someone who can rewrite rows and recompute the chain defeats this check. Decision receipts are recorded but unsigned. The trail covers only events recorded since capture started.  
- Platform roles do not create legal authority. Your organisation's agreements provide it.  
- TRE levels enforce separately granted grants and their scope on the server. Platform authorisation checks enforce them, not user-interface restrictions alone.