# For Researchers

This document is for analysts and data scientists who do research in a Nuvolos Trusted Research Environment (TRE). It explains how your project works, how you bring data in, how you run analysis, and how results leave. A TRE project runs at Controlled (L1), Locked (L2) or Enhanced (L3). All three are offered, on cluster classes with signed-off evidence. Open (L0) is ordinary Nuvolos, which is not a TRE.

### Your project in 60 seconds

Your project is one space. Its protection level applies to every instance, application and data path in it. An instance is a work area inside the space that holds files and applications. It is not a separate security boundary. Ordinary Nuvolos lets you download files, create download links, export applications and publish content. TRE projects do not offer those routes.

Five things differ from ordinary Nuvolos:

1. Datasets come in through the import airlock. The request is held in quarantine and checked. A custodian who is not the requester decides. For the first version of a new dataset, the requester is the data steward of the dataset space, not a project member. The custodian sees the check results and checksums and can open the quarantined files: read-only in the quarantine viewer at Controlled, and only inside a contained reviewer session at Locked and above. Project compute cannot reach quarantine. An undecided request expires after 3 days by default (the organisation can set 1 to 14 days), and its quarantine is purged when the request reaches a terminal state. The clock pauses while the request is held or returned, and while the project is frozen. An approved request publishes an immutable, read-only dataset version, and your project mounts it read-only once the controller representative has agreed access and the project is active. Working files are a separate lane at Controlled (see Uploading working files below).  
2. Software comes from the supported catalogue at Controlled, and environments reach Controlled only as images built and checked in Open. At Locked and Enhanced, only approved software at pinned versions runs.  
3. Files enter and leave through the airlocks. At Controlled, the channel register lists the other governed routes: working-file upload, approved destinations and the model gateway (see 07 §7.5). Results leave through the output airlock only after human review.  
4. At Locked and Enhanced, you submit batch jobs instead of opening interactive sessions. The work has no internet access.  
5. AI use is governed. At Controlled, model calls go through the platform model gateway to approved providers (see 07 §7.5). Agents run at Open and Controlled only, and each one has a named human sponsor. Locked and Enhanced have no outside model or API calls and no agents.

In this document, a session means one running application, not a login to Nuvolos.

A project never moves to a lower level in place. Moving to a higher level needs re-approval. If work needs less protection, a new space at the lower level is created, and the approved material moves to it through both airlocks, using the two-decision route. The statistical exception described under Getting results out applies to moves too. The recipient is the destination space's import quarantine, never a person's device. A same-space copy does not cross a boundary.

## Which level you are in

Your level decides which tools, sessions, connections and AI services you can use. If you are not sure which level applies, ask your project manager. The table compares the levels on the points you meet most often.

|          | Controlled (L1)                                                                                              | Locked (L2)                                                                                       | Enhanced (L3)       |
| :------- | :----------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------ | :------------------ |
| Sessions | Interactive applications from the catalogue, behind the remote-desktop sidecar                               | No interactive sessions; batch jobs only                                                          | Same as Locked (L2) |
| Software | Supported catalogue; software requests go through a review route. Environments arrive as images built in Open. No installs or interactive builds in a session                                               | Approved, pinned versions; no self-service installs                                               | Same as Locked (L2) |
| Internet | Default deny. DNS resolves only egress-ledger destinations. Platform APIs, the model gateway and egress-ledger destinations are reachable                                           | None. Internal DNS only, which refuses and logs external lookups, and a closed list of platform APIs that return no free text to you                                                             | Same as Locked (L2) |
| Data     | Approved datasets and project working areas                                                                  | Approved, versioned datasets, mounted read-only                                                   | Same as Locked (L2) |
| AI       | Catalogue models. Outside providers only through the model gateway, and only where the data owner and project owner approve them, and the information asset owner's conditions or the controller representative's authorisation permit it. External providers are off by default for projects recorded as holding personal data. That attribute is set by the controller representative and defaults to yes until it is set. Agents run here, each with their own identity and a named sponsor. | Approved AI and machine-learning code inside batch jobs; no outside model or API calls; no agents | Same as Locked (L2) |
| Outputs  | Airlock; one assigned independent checker                                                          | Airlock; two independent checkers, both approve                                                   | Same as Locked (L2) |


Controlled feels like ordinary Nuvolos inside a governed perimeter. Locked feels like sending your code to the data and reading the results later. Enhanced runs on a dedicated deployment with tighter platform operator access. The hosting operator runs the underlying infrastructure. The hosting operator may be Nuvolos, your organisation or a provider. Platform operators are not project roles. Which party holds the controller, processor and sub-processor roles, and who gives incident notice, depends on the deployment model. See Roles by deployment model in 04.

## Your working environment

Your working environment has several storage areas, and each one behaves differently. Check which area holds your work before you end a session.

### Storage areas

| Area                                             | Shared with                                                                                                 | Survives restart                                                                | In snapshots                                                   | Use for                                                          |
| :----------------------------------------------- | :---------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------ | :------------------------------------------------------------- | :--------------------------------------------------------------- |
| Workspace                                        | Everyone using the instance                                                                                 | Yes                                                                             | Yes                                                            | Shared project files and team working data                       |
| Personal                                         | Yours alone in that instance by default. In shared-mode applications, the home area is shared by all users. | Yes                                                                             | No. Personal areas are not captured in snapshots. | Your own notebooks, scripts and drafts                           |
| Application                                      | Everyone using that application in the instance                                                             | Yes                                                                             | Yes, with the application configuration and installed packages | Installed packages and application settings                      |
| Temporary (ephemeral)                            | Only the running session                                                                                    | No. It is node-local and is removed when the session stops. Keep anything you need in a persistent area. | No                                                             | Scratch files during a computation                               |
| Large File Storage, where the deployment uses it | Applications that mount it                                                                                  | Set per deployment                                                              | No                                                             | Very large, mostly static data. Retention is set per deployment. |


Workspace, Personal and Application areas persist across application restarts. Temporary storage does not, so save outputs to a persistent area during long computations. Personal is not a confidentiality boundary, because it sits inside the instance. A shared-mode home area is never cleaned up when access is revoked.

Copying data inside the project follows the access rules of the instance and the dataset. Those rules are your instance role, your data-use grant and the dataset's approval. Where the permitted data differs, the project uses separate spaces. Moving content into another space is a governed crossing, not a copy. It goes through the two-decision route.

At Locked (L2) and Enhanced (L3), you work through batch jobs. Jobs run in isolated storage, and their results go to the job's output area. See the batch job walkthrough below.

### Effective access

Nuvolos shows who can reach your project, each dataset and each instance, and why. Each access has a basis: an explicit grant, a role derived from another role, an automatic assignment or a dataset approval. An access whose origin cannot be determined appears as unknown.

Joining a project does not make you an editor. An editor role comes from an explicit invitation or an administrative assignment. An invitation does not approve a dataset. People from outside the tenant can take part as guests, but only in the roles and duties that 06 §3 allows a guest to hold, and a guest never has data access. At Controlled and above, every grant is named for you and takes effect only when you accept it. Until the project is active, grants stay pending. Mounts, data-use grants, sessions, runs, jobs and imports also wait for activation. Setting up the project before then touches no data. Any holder can resign a role, grant or duty. A grant ends at once. A role or duty the level requires ends when a successor accepts or after 14 days, whichever is first, with notice at Controlled. At Locked and above, resigning the last AUDITOR or BREAK_GLASS_REVIEWER, or any reviewer at Enhanced, takes effect only when a successor accepts or ORG_OVERSIGHT approves it (06 §9).

Before you work, complete your organisation's onboarding and access requirements. Sensitive work also waits until the project and dataset approvals are in place.

Instance roles decide what the platform lets you do. An instance role is the role you hold on a specific instance.

At Controlled, reading content, starting applications and submitting command runs need an instance role plus a data-use grant. Review access is separate: a checker sees the content of the request it is assigned to. That is not data access and needs no data-use grant. A guest checker from outside the tenant has the same review access and no data access (06 §3). The data-use grant is issued per person, project and dataset. It is issued once the controller representative has agreed the project's access, the project has approved you, and every training or eligibility condition is met. At Locked and Enhanced, you hold `BATCH_RESEARCHER` together with a data-use grant. That role does not give access to project files or sessions. The data-use grant lets your approved jobs read the dataset, and you never read content before release.

| Activity                                                   | Editor                                                 | Viewer        | Observer                       |
| :--------------------------------------------------------- | :----------------------------------------------------- | :------------ | :----------------------------- |
| Read files                                                 | Yes                                                    | Yes           | Root `README.md` only |
| List files                                                 | Yes                                                    | Yes           | No                 |
| Download files                                             | Yes (L0 only)                                          | Yes (L0 only) | No                             |
| Query tables                                               | Yes                                                    | Yes           | No                             |
| Modify files                                               | Yes (L0, L1). Not held by researchers at L2 or L3                           | No            | No                             |
| Create snapshots                                           | Yes                                                    | No            | No                             |
| Start applications                                         | Yes (L0; L1 from the catalogue, with a data-use grant). No at L2 and L3 | No            | No                             |
| Invite users, create instances, change space configuration | No                                                     | No            | No                             |

Observer exists only in dataset spaces. It can only view the root Workspace `README.md` and request a viewer role.

At Locked and Enhanced, researchers hold `BATCH_RESEARCHER`, not an instance role. It reads run records, platform status lines, disclosure reports, and the names and sizes of files in a job's output area. When output-name anonymisation is on, which it is by default at Locked and Enhanced, the names are platform-assigned. It promotes outputs by name into project files. It never reads project files, never starts a session and never sees file content before release. Job members are the project members who hold the instance role for the job and, at Locked and above, the space's `BATCH_RESEARCHER` holders.


In Open (L0), a space administrator is treated as an editor on every instance in the space. At Controlled, Locked and Enhanced, the space administrator role carries no authority, so administration and data access are separate. At Open, grant that role only to people who are authorised to read everything in the project.

## Sessions behind the remote-desktop sidecar

In Controlled (L1), no application interface reaches your browser directly. A remote-desktop sidecar sits between each application and you. It controls what can move in and out of the session.

Copy-out is always blocked. It is not a space setting, and no bypass can lift it. Paste-in follows the space's clipboard policy, which is `block`, `limit` or `allow`. The Controlled default is `limit`, with a byte cap of 1 KiB per paste. A space may set `block`. `allow` still respects the deployment byte cap. Every clipboard and transfer attempt, allowed or refused, is recorded with its direction, size and outcome. The record never holds clipboard content.

1. You start an application. It runs in its own container inside the project.  
2. The application listens only inside the workload. Only the sidecar can reach it.  
3. The sidecar shows the application in an isolated browser for web apps, or in a desktop session for desktop apps.  
4. You see the screen. The sidecar streams the screen to you. Clipboard and file movement pass through separate controls.  
5. Each allowed and refused clipboard attempt is recorded with its direction and size, and with its outcome. The content is never recorded. File transfer attempts are recorded in the same way.

The table shows what you can and cannot move.

| Action                                       | Result                                                                                         | What to do instead                                                                |
| :------------------------------------------- | :--------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------- |
| Copy text out of the session to your device  | Always blocked.   | Send results through an output request. Do not retype or photograph them.         |
| Paste text into the session from your device | Allowed, limited or blocked by the space's clipboard policy. Allowed and refused attempts are recorded (see 07 §7.5). | Paste snippets of up to 1 KiB, or ask your project manager about the space policy. |
| Transfer files into or out of the session    | Blocked in both directions, apart from the governed routes (see 07 §7.5)                                                                     | Submit an import request for a dataset, or upload a working file where your space allows it. Use an output request for files going out. |
| Application on a Guacamole or direct web-IDE channel | No server-side clipboard, transfer, download or print controls, so it is not offered at Controlled (L1). | Use a KasmVNC application. |
| Download from the in-session browser         | Disabled                                                                                       | Use an output request.                                                            |
| Print from the in-session browser            | Disabled                                                                                       | Use an output request.                                                            |
| Open the application's direct address        | Not exposed                                                                                    | Work through the session window.                                                  |

### Limits

- The sidecar controls clipboard and transfer, not pixels. Screenshots, photographs, retyping and on-device text recognition remain possible at every level.  
- Streaming adds latency to interactive work.  
- Paste-in brings data into the session, so it is a data-entry route as well as a convenience. Pasted content enters without an import check. Working files enter through the upload lane, which runs its checks, and datasets enter through the import airlock.  
- An application that cannot run behind the sidecar is offered at Open only, not at Controlled (L1).  
- Browser surfaces and web IDEs without a server-side control point are not offered at Controlled (L1). Nuvolos does not count them as protected.

## Software and packages

Your project's catalogue lists the software the deployment supports, at the versions it lists. At Controlled, the image digest of every session and job is recorded. From Locked upward, only approved, pinned images run, and the platform enforces that allow-list.

### The catalogue

Nuvolos builds your project's catalogue from three sources. These are what the deployment supports, what the project's protection level and agreement permit, and any licences the organisation has arranged. Entries can include familiar tools such as JupyterLab, RStudio and VS Code. Some applications use a bring-your-own-licence arrangement. Check the licence before you plan work around one.

If something is not in the catalogue, raise a software request. The request names the tool, the version, the purpose and any licence details.

A software request is made through the request route in the product. It runs in three steps.

1. Submit the software request through the request route.  
2. At Controlled and above, your project manager (or project owner) confirms the research need, and the image manager approves the security risk. The platform operator may add a recommendation to the request. At Open, the platform operator may decide. You never approve your own request, and an agent never decides.  
3. If it is approved, the software appears in the project catalogue as a supported configuration. At Locked and above, an approved image joins the approved, pinned list.

Refusals usually give one of four reasons: no licence, incompatible with the protection level, no approved version, or a security review outcome that the deployment cannot support.

### Versions and pinning

At Locked (L2) and Enhanced (L3), only approved, pinned versions run, and self-service installs are off. At Controlled (L1), each catalogue entry lists its supported versions, and the image digest of each session is recorded. Ask for a different version through a software request.

### Packages

At Controlled, packages arrive only inside an environment image, built and checked in Open. Nothing is installed over the network or built interactively in a session.

- Ask for a package that the image does not include through a software request.  
- Use what the environment image provides. Anything else goes through a software request.  
- Packages in an image are part of the application when it starts. Snapshots of the application keep its installed packages.  
- An install over the network from inside a session is refused at Controlled. At Locked and Enhanced, self-service is off.

Example: A researcher needs a statistical package that the environment does not provide. They raise a software request that names the package, its version, its purpose and its licence. Until it is approved, they use an alternative that is in the catalogue.

### Containers and images

Export of an application as a Docker image is not available in a TRE project. Custom containers and self-built images are outside the Controlled (L1) controls. An environment built in Open can reach Controlled as an image, through the software request route, once it has been checked.

### Recovering a broken environment

If an application stops working after a package change, use the smallest reset that fixes it.

1. Clear settings stops **every running application in the instance**, creates a backup snapshot, and clears **all applications'** hidden configuration in your home area (or the shared home). It is not scoped to the selected application.  
2. Factory reset resets the application library. At Controlled there are no interactive installs to lose, because the environment is the image the application started from. If the image itself is broken, raise a software request.  
3. Restore the application from a snapshot if the first two steps do not fix it.

### Limits

- Nuvolos records the image each session and job ran from. The record shows what ran.  
- An application that is not in the catalogue does not start.

## Budgets and compute

Accounts hold credit balances, which the account or wallet manager funds. The resource-pool manager sets the budgets and limits for the pool and its space mappings. A budget is a hard cap: work stops when it is reached. Budgets do not reserve capacity. A budget stop never suspends the project. It stops every write, application run, job run and other read or write of project data, and it never deletes anything.

Depending on the resource and subscription, budgets and credits can fund:

* Interactive compute runs (L0,L1)  
* Batch job runs (L0 to L3)  
* Agentic workflows (L0, L1)  
* Storage (L0 to L3)

A credit shortage stops credit-based applications. 

To protect your work from a budget stop:

1. Check usage against the budget before you start a long computation.  
2. Save intermediate results to a persistent area as the work runs.  
3. Stop sessions you no longer need. Stopping ends the session compute charge. The automatic stopper applies the deployment's inactivity limit: 6 hours for research, 1 hour for scaled and student, 0.5 hour for a prestarted scaled app, and up to 24 hours where the space allows a longer inactivity limit.  
4. For batch jobs, declare every output you need. The platform copies declared outputs to the job's output area when the job reaches its final state. Checkpoints are not outputs, and they are never published.

### Limits

- Storage and other separately metered services can still incur charges after a session stops.  
- Cost controls are not access controls. Enabling elastic sizes or GPUs never widens who can see which data.

## Working in Controlled (L1)

In Controlled (L1), you start permitted applications, open approved data and save your work in the project. Your work lives in the storage areas described above, so check them before you stop.

Sign-in uses multi-factor authentication. The identity provider enforces it, and the platform checks it on every sign-in. At Controlled and above, personal API keys are refused on TRE routes unless minted from an MFA sign-in, and they live at most 12 hours. Agent keys at Controlled are minted from the sponsor's MFA sign-in, last 12 hours and are renewed through workload identity. A federated sign-in with no MFA assertion is stepped up to MFA or refused. Guests from another organisation sign in through federation with their own organisation's identity provider, or through an invited account with MFA, and are shown as guests everywhere.

Starting an application creates a session with its own identifier. A session can be refused at start if its image is not in the catalogue, the account or space does not enable the requested resource, its channel has no server-side controls, you lack a data-use grant, or the project is not active.

Session history records start, stop, runtime and size for each session. A session stops when you stop it, after a period of inactivity, when a platform operator acts, when its budget is reached, when access is revoked, or when the project is suspended or closed. Check the session history for the reason.

Session logs hold the session's own output. They can contain sensitive content, and they are separate from the audit trail. Session logs are kept for 14 days by default. Your organisation can change this. A preservation hold keeps them while it applies. Save anything you need to keep in a persistent area. Session log content is visible only inside the running session, and reading it needs a data-use grant. Outside the session, you see platform status lines only: start, stop, exit state and size. In shared mode, everyone using the instance shares one running application and one home area. Do not put personal credentials in a shared home.

### Uploading working files

At Controlled, you can upload working files into your project, such as scripts, notes and other material that is not a dataset. Tabular files need a declared purpose and a direct-identifier scan. Keeping datasets out of this lane is your obligation. The platform detects some cases but does not block them. A dataset still comes in through the import airlock.

- Every upload passes the required checks: a malware scan and a file-type allow-list. Tabular files also pass a direct-identifier scan.
- Under the default `limit` policy, each file is capped at 100 MiB. Tabular files are capped at 10 MiB each under every policy.
- Your space's policy sets the lane to `block`, `limit` or `allow`. `block` turns the lane off. `limit`, the default, applies the checks and the 100 MiB cap. `allow` applies the checks and the deployment's maximum file size instead. Ask your project manager which setting applies to your space.
- The allow-list admits common working formats: code, text, notebooks, tabular data, images and documents. Any other file type is refused and goes through the import airlock.
- Every upload is recorded in the audit trail.

Reading an uploaded file needs the same instance role and data-use grant as any other project file.

You must not:

- Use download links, application export, snapshot download, or publish and distribute features. The platform refuses them and opens a request form instead.  
- Export an application as a Docker image. That feature is not available in a TRE project.  
- Use git clones, external cloud mounts or external storage to move data out, unless the project's egress ledger approves them. Every destination needs three people to approve: the data owner, the project owner, and the information asset owner or the controller representative, who must be a third person. The channel register (see 07 §7.5) lists the routes.  
- Send project data to a model or service outside the project. Models are reached only through the platform model gateway, and only for providers that the data owner and project owner have approved, plus the information asset owner or the controller representative as a third person. Gateway records, prompts and responses, are project data, and reading their content needs a data-use grant.  
- Put personal credentials in a shared home area.  
- Move content into another space. That is a governed crossing, not a copy, and it uses the two-decision route. Moves keep the release route, so the statistical exception described under Getting results out applies to them.

## Working in Locked (L2) and Enhanced (L3)

In Locked (L2) and Enhanced (L3), you do not open an interactive session on the sensitive data. You submit analysis code that runs as a batch job against an approved, versioned dataset. There is no interactive session for researchers. Checkers use a contained reviewer session to inspect staged results.

### Batch job walkthrough

1. **Prepare the code.** Write code that reads the approved dataset version as read-only input. Write results to the job's declared outputs. There is no dry run on the sensitive data at Locked. Run the code on synthetic data at Open or Controlled first. Clear notebook outputs, and remove sample records, keys and tokens.  
2. **Declare the job.** Name the approved, pinned image the job needs, the approved job input and the command. Set resources within the approved set, a wall time and a credit budget.  
3. **Get the input approved.** Submit a job-input request for the whole job input and the image. Your code travels in this request, and there is no other way to bring code into the project. One assigned checker approves a byte-for-byte copy. Any change invalidates the approval. Required checks confirm that the image is on the approved, pinned list, that the input bytes match the snapshotted selection, and that the submitted code passes a malware scan. Declared packages must be approved versions. Secrets arrive through the `secret_request` airlock.  
4. **Submit.** The job passes seven submit checks in order: pause, matrix, level, project state, pool, placement and cap. A refused job shows the reason in its run record. Request what is missing, then submit again.  
5. **Run.** The job runs in isolated storage. It has no internet access. It reaches only an internal DNS resolver, which refuses and logs external lookups, and a closed list of platform APIs fixed in the deployment agreement, none of which returns free text to you. Approved AI and machine-learning software can run inside the job. Outside model or API calls cannot. A running job may write checkpoints to its checkpoint area inside the project. Checkpoints are never published. They are not copied to the output area, cannot be staged for release, and are removed with the run under the project's retention. A rerun or retry resumes from them only under the same approved input and image digest.  
6. **Follow progress.** The run record shows the job's status, the platform status lines and what the job used.  
7. **Collect outputs.** When the job reaches its final state, the platform copies the declared outputs into the job's output area. The copy is immutable. Nothing in it leaves the project or becomes a release candidate on its own, so stage only what you need. See Output area and staging for promotion by name and the disclosure report. Job logs reach you only through a `job_log` output request, which passes a secret and credential scan and range and size limits. At Locked and Enhanced, the run record gives the refusal reason and nothing more. There are no tracebacks or debug output.

Example: A job needs a specific approved version of a statistics library. The declaration names that version. If the job asks for a version that is not approved, the platform refuses it, and the run record shows the reason. The researcher raises a software request and resubmits once the version is approved.

### Run record fields

| Field                | What it shows                                                                   |
| :------------------- | :------------------------------------------------------------------------------ |
| Run status           | The job's current state, from submission to completion or failure               |
| Refusal reason       | Why the platform refused the job before it started, and the next step           |
| Declared environment | The approved software and versions the job declared                             |
| Dataset version      | The approved, read-only version the job read                                    |
| Resources used       | What the run consumed against its approved resources                            |
| Disclosure report    | Per output, a pass or fail for each required check, with no content. Outputs are listed by their assigned names. Check outcomes reach you before release, and they are a listed residual channel (see 07 §7.5). |
| Recorded image       | The image the job ran from, with its digest. At Locked and Enhanced, only approved, pinned images run. |

### Output area and staging

The run's output area stays inside the project. Nothing leaves it until you stage files and submit an output request. The output area is not the staging area. It holds a job's raw results. You see the names and sizes of its files, not their content, until release. When output-name anonymisation is on, which it is by default at Locked and Enhanced, the names are platform-assigned, and the real names appear only after release. Sizes stay visible. The data owner sets the flag for each space. You can promote outputs by their assigned names into project files without reading them. Each job's disclosure report shows, for each output, whether it passed or failed each required check. It shows no content, and you can read it. The staging area holds the exact bytes you submit for release.

1. Check your code's design before you stage it. Output names are assigned by the platform when the flag is on, so your code must not put data into file names or sizes. Checkers inspect content in a contained reviewer session.  
2. Stage the exact files you want to release, by their assigned names as shown in the output area.  
3. Submit the output request, as described in the next section. The platform produces a coverage report of everything you staged, so review shows what was and was not selected.

Changing a file after you submit an output request invalidates the frozen manifest. Finish all edits before you submit.

### Limits

- Batch jobs run only on approved, pinned software. A job that needs a new package waits for a software request.  
- A job cannot reach the internet or call an outside model. Locked (L2) and Enhanced (L3) have no runtime agents.

## Getting results out

Results leave through the output airlock, and a human decides every release. At Controlled, the channel register (see 07 §7.5) lists the other governed routes. The airlock checks the exact bytes you submit, not the files you meant to send. The steps below take a result from staging to delivery.

1. Choose the exact files and state their intended use. If you try a refused route, such as a download link, the platform opens a request prefilled with those items.  
2. Stage the exact bytes in the project's staging area. You cannot copy them to a laptop, a share link or a chat attachment.  
3. Submit the request. The platform freezes a manifest that lists every item you selected, with a checksum of its bytes, and produces a coverage report of everything staged. Anything staged but not selected is not released and never blocks release, and the coverage report shows it. A selected item that the coverage report does not cover is a coverage gap, and it blocks release.  
4. The required checks run on the frozen manifest. They cover manifest integrity (checksums), the file-type allow-list, a malware scan, a secret and credential scan, statistical disclosure control on tables (a minimum cell of 10, which the data owner can raise but never lower, with dominance and differencing checks against earlier releases), and cleared notebook outputs. Model weights and fitted model objects are flagged and stay inside unless the uninspectable-output policy allows them. A required check that fails or does not run puts the request in Held and blocks release, except a failed statistical disclosure check, which sends the request to In review, flagged "statistical check failed: exception required". Release then waits for the checker's recorded rationale and the data owner's approval. The check report advises the checker, and checks never approve. The data owner also approves the source of the request, bound to its fingerprint. Release needs that approval.  
5. Checkers review the frozen manifest. In Controlled (L1), one assigned, independent checker reviews it, opening each selected item read-only in an inline view. The inline view is rendered behind the sidecar with the same controls. In Locked (L2) and Enhanced (L3), two independent checkers review it in a contained reviewer session, where staged content is mounted read-only. Neither checker can download the material, and both must approve.  
6. The checker makes one decision, with reasons where needed:  
   - **Approve:** the checker approves the exact frozen content. The data owner or a `RELEASE_AUTHORITY` holder must still release it.  
   - **Return for changes:** nothing is released. You prepare a new version that addresses the reasons.  
   - **Reject:** the request closes with reasons, and the record is kept. You can submit a corrected request later. At Locked and Enhanced, a disagreement between the two checkers returns or rejects the request.  
7. An approved result is delivered through a single-use link, bound to the named recipient. For an external recipient, the link also needs a one-time code, which is checked before the link is claimed. At Controlled, the code goes to their email address by default. At Locked and Enhanced, it goes by text message to a phone number recorded with the recipient when the release is requested. No session or access token appears in a URL. A delivery link is a single-use capability URL, hashed at rest and redacted from logs. It goes only to a recipient authorised under the data owner's policy, and by default it lasts one hour, never beyond the link ceiling of 30 days from submission. You receive it only if you are separately authorised. A failed transfer shows as not delivered. A release authority can re-issue the link within 7 days of release.  
8. If any byte changes after approval, the approval no longer applies. The changed content is re-manifested and reviewed again.

### Who decides

| Role                   | Authority                                                                  | Cannot be                                                                                   |
| :--------------------- | :------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------ |
| Requester (you)        | Creates and submits the request. Responds to requested changes.            | The checker on your own request                                                             |
| Data owner | Gives source approval bound to the request fingerprint. At Locked and Enhanced, gives new-dataset admission for a dataset new to the project, before its first mount and before any data-use grant on it in the project. Nominates `RELEASE_AUTHORITY` delegates. | Anyone not authorised under the data agreement |
| Release delegate (`RELEASE_AUTHORITY`) | Releases approved content against a current source approval. A live data owner nominates it. | The requester of the request; at Locked and Enhanced, a checker on it                                              |
| Checker                | Examines the frozen request and records a decision                         | The requester, the sponsor of any agent involved, or any agent, service or machine identity |
| Recipient              | Receives approved content through a single-use link after declaring that recipient on the request | Anyone the data owner did not approve for this request                                      |
| Project owner | Sets the purpose and terms. Approves a person for a data-use grant, and switches on pay-as-you-go for the space. Where the project uses the small-team route (Controlled and Locked only), a sole owner who is also a researcher may approve their own grant (06 §7.8). | Approving its own request |
| Project manager  | Writes, submits and manages the project. Does not approve or assign checkers                                 | A substitute for the data owner's authority |
| Membership administrator (`MEMBERSHIP_ADMIN`) or organisation manager | Assigns checkers. Holders of `EDITOR` or `BATCH_RESEARCHER` in the space do not, except through the small-team route | Assigning themselves as a checker |
| Data custodian | Decides imports and approves each dataset version, which publishes it | The requester of an import, including a data steward, or the creator or requester of a dataset version; never an agent or machine |
| Data steward (dataset-space import requester) | Submits the import request for a dataset in a dataset space, including the first version of a new dataset. Granted by an organisation manager | The custodian who decides that same import |
| Controller representative | Agrees the project's access to a dataset, as a recorded decision for that dataset, project and purpose | Setting dataset conditions or approving dataset versions |
| Information asset owner | Sets, changes and revokes the conditions on a dataset and its versions. A change or revocation suspends dependent data-use grants until the controller representative re-agrees. Affected instances freeze pending custodian review | Agreeing project access, or approving dataset versions                                                 |

You cannot release your own request. At Locked or Enhanced, neither checker can release.

The data custodian decides imports and approves each dataset version, which publishes it. The controller representative agrees a project's access to a dataset. The information asset owner sets the conditions on a dataset before its first mount. The data owner gives source approval for outputs, and the data owner or a `RELEASE_AUTHORITY` holder releases them. Each of these is a separate decision, and the data owner takes none of the three dataset decisions. At Locked and Enhanced, a dataset new to the project also needs the data owner's new-dataset admission before its first mount and before any data-use grant on it in the project. Publishing the dataset version is a separate event. Later versions go from custodian approval straight to publication, and admission is repeated only if the asset-owner conditions have changed. Checker assignment is an administrative duty. It is not release authority. Guests from outside the tenant can hold the controller representative, information asset owner, custodian, data steward and checker duties, as 06 §3 lists. A guest never holds an instance role, `BATCH_RESEARCHER`, a data-use grant or data access.

Once the organisation has any space at Controlled or above, its `ORG_OVERSIGHT` holder and its organisation managers are separate people, so an approval under oversight, such as the ceiling of allowed model providers, never comes from a manager (06 §8). If an organisation has no live organisation manager, actions that need one wait. Your project keeps running until a new manager is in place (06 §9).

Your request moves through these states. Output requests run Submitted, Checking, In review, then Approved, Returned for changes or Rejected. An approved request is Released and then Delivered. Held, Withdrawn and Expired are side states.

| State                | Meaning                                                                                               |
| :------------------- | :---------------------------------------------------------------------------------------------------- |
| Submitted            | The frozen manifest is accepted. The required checks are queued.                                      |
| Checking             | The required checks are running on the frozen manifest.                                               |
| In review            | A checker is examining the request. At Locked and Enhanced, it stays here until both checkers decide. A request with a failed statistical check also comes here, flagged `statistical check failed: exception required`. |
| Approved             | The checker has approved the exact frozen content. Release is a separate act for the data owner or a `RELEASE_AUTHORITY` holder. |
| Returned for changes | Nothing is released. The requester revises the content to answer the reasons.                            |
| Rejected             | The request is closed with reasons, and the record is kept.                                           |
| Released             | The data owner or a `RELEASE_AUTHORITY` holder has released the approved content, and a single-use delivery link is minted.                    |
| Delivered            | The authorised recipient has retrieved the approved content.                                          |
| Held                 | A required check other than a failed statistical check failed or did not run, so the request cannot be approved or released. A held request can be rerun (it returns to Checking once the check is rerun or the problem is fixed), returned for changes, or withdrawn. It cannot be approved or rejected while held. |
| Withdrawn            | You closed the request before a decision.                                                             |
| Expired              | The request closed without a decision. An undecided request expires after its 30-day long-stop, which keeps running while the request is held. An approved request expires when its 7-day release window closes unreleased. Both windows pause while the project is frozen.                                             |

Waits are measured and shown, not promised. Nuvolos does not promise a decision time. Overdue requests escalate or expire, and they never release automatically. If no checker is available, the output stays inside the project.

### What checkers look for

Checkers look at each item. They also look at how it relates to earlier releases from the same project. The table lists the usual concerns and what helps. The required checks run before review, on the frozen manifest. They cover the same items as in the release steps above. A failed or missing required check puts the request in Held, except that a failed statistical check goes to In review, flagged.

| Output                       | What the checker looks for                                                   | What helps                                                                      |
| :--------------------------- | :--------------------------------------------------------------------------- | :------------------------------------------------------------------------------ |
| Tables and result sets       | Small counts that could identify a person, and values that can be derived    | Aggregate results, and apply the project's small-cell threshold                 |
| Repeated releases            | Differencing: safe-looking releases that together reveal a suppressed value  | Explain how each release relates to earlier ones, and avoid near-duplicate cuts |
| Code and notebooks           | Embedded data, sample records in cell outputs, and credentials               | Clear cell outputs, and remove data, keys and tokens before staging             |
| Models and weights           | Memorised records. A model is not safe merely because it is not the dataset. | Agree the uninspectable-output policy before training. Models stay inside by default.         |
| Figures and documents        | Small extracts and identifiable detail                                       | Keep extracts minimal, and check captions and annotations                       |
| Logs, prompts and AI records | Project data that may contain sensitive content. Reading its content needs a data-use grant                              | Stage only what you need, and review them like any other output                 |
| Packages and archives        | Contents, not filenames                                                      | List every file in the manifest, and do not bundle extras                       |

Binary and proprietary files may not be inspectable. The uninspectable-output policy, set by the data owner with the project owner able to propose it, decides whether they can leave. The default is that they cannot. The checker records the basis for the decision.

### Writing an output request well

A clear request helps the checker decide without a return for more information. Write the purpose and usage note for a checker who has not seen your analysis. Each item in the manifest needs these fields.

| Field                        | What to enter                                                                              |
| :--------------------------- | :----------------------------------------------------------------------------------------- |
| Item                         | Each file or item you select from the staging area                                          |
| Checksum                     | Recorded for each item from its exact bytes, at submission. Written once.                  |
| Output kind                  | Table, figure, code, document, model, log, package or archive                              |
| Source                       | The approved dataset version and the analysis code that produced the item                  |
| Purpose and usage note       | What the output is, why you need it, and who will use it                                   |
| Disclosure steps             | The thresholds you applied, the rows or columns you removed, and the values you aggregated. For a batch output, the job's disclosure report supplies the per-output checks |
| Relation to earlier releases | How the item relates to earlier releases from this project                                 |
| Recipient                    | You declare the recipient. The data owner approves the request fingerprint, which covers the exact named recipient, the destination and the phone number used for the one-time code, before release. |

A good purpose and usage note states five things:

- What the output is, in one sentence.  
- Which dataset version and code produced it.  
- Who will use it, and for what purpose.  
- Which disclosure steps you applied, and what you removed.  
- How it relates to earlier releases, including any near-duplicate.

Example: "Table of counts by region for the funding report. Produced from the approved dataset version and analysis code at the version listed. Cells under the project threshold are merged into an other group. It differs from the previous quarter's release only in one age band."

### Preparing each output type

- **Tables:** Aggregate to the level the question needs. Apply the project's small-cell threshold. Remove any value that can be worked out from another row or from a total.  
- **Code:** Clear all cell outputs. Remove data, keys, tokens and passwords. Check comments for sample records.  
- **Figures:** Keep extracts minimal. Plot summary values rather than individual records where you can. Check captions, axis labels and annotations.  
- **Models:** Agree the uninspectable-output policy before training. A model stays inside by default. Do not stage weights or fitted model objects unless the uninspectable-output policy allows it.  
- **Logs and AI records:** Stage only what you need. Review them like any other output.  
- **Packages and archives:** List every file in the manifest. Do not bundle extra files.

### Disclosure-control checklist

Work through this list before you submit the request.

- [ ] The manifest lists exactly the items you intend to release. Anything staged but not selected stays inside and is not released.  
- [ ] Each table applies the project's small-cell threshold, and no value can be worked out from another row or total.  
- [ ] Code has no cell outputs with records, and no keys, tokens or passwords.  
- [ ] Figures show no individual record. Captions and annotations are checked.  
- [ ] No model weights or fitted model objects are staged unless the uninspectable-output policy allows them.  
- [ ] Logs and AI records are staged only where needed.  
- [ ] Archives contain only the files listed in the manifest.  
- [ ] The purpose and usage note states the source, the disclosure steps and the relation to earlier releases.  
- [ ] All edits are finished. Any later change needs a new manifest and a new review.

### Limits

- A required check that fails or does not run puts the request in Held and blocks release, except that a failed statistical rule goes to In review, flagged. The check report assists the checker and never decides. A failed statistical rule can pass only on the checker's recorded rationale together with the data owner's approval for that request. A check that did not run never passes, and malware, secret, integrity and file-type checks have no exception.  
- Binary and proprietary files may not be inspectable, so the uninspectable-output policy decides whether they can leave.

## Worked examples

These examples use generic values. Your project's thresholds, approvals and software will differ. Example 2 describes a Locked (L2) project.

### Example 1: Controlled (L1), importing a dataset and releasing two summary tables

1. You submit an import request. It names the source (a platform snapshot, an upload, a URL or an object-store location), the purpose and the intended use. If the dataset is new, the data steward of its dataset space submits the first version instead.  
2. The platform copies the source into a quarantine for this request and freezes a manifest with checksums. The required checks run on the quarantined bytes. A failed or missing required check blocks approval.  
3. A custodian who is not you reviews the request and approves it. The custodian sees the check results and checksums, and opens the quarantined files read-only in the quarantine viewer. Approval publishes an immutable dataset version, bound to the source digest. The information asset owner sets the conditions before the dataset is first mounted.  
4. The controller representative agrees your project's access to the dataset. Once you hold a data-use grant for it and the project is active, you open an interactive application in your instance. The dataset is mounted read-only, and you save derived files in Workspace or Personal.  
5. You produce two tables. One gives counts by region. The other gives mean values by age band. Apply the project's small-cell threshold. Check that no value can be worked out from another value.  
6. You stage the two tables by name. You write the purpose and usage note, and you submit the request with its manifest.  
7. The required checks run on the frozen manifest, and their report advises the checker. One assigned, independent checker reviews the frozen manifest and approves it.  
8. The data owner, or a `RELEASE_AUTHORITY` holder, then releases the tables. The approved tables go to the authorised recipient through a single-use link.

### Example 2: Locked (L2), a batch regression job and releasing coefficients

1. You prepare the code. It reads the approved dataset version as read-only input. It fits a regression and declares three outputs: a coefficient table, a fit summary, and a plot of fitted values against observed group means. The plot shows group summaries, not individual rows. You clear the notebook outputs.  
2. You declare the job. It names the approved, pinned statistics image and the approved job input. Its resources sit within the approved set.  
3. You request approval of the job input, then submit the job. One assigned checker approves a byte-for-byte copy of the input and the image. The job passes the seven submit checks, and the run record shows it as accepted.  
4. The job runs in isolated storage with no internet access. The run record shows its status and what it used.  
5. The output area shows you the assigned names and sizes of the three outputs, not their content. You decide what to release. You can promote a file by its assigned name without reading it, and the job's disclosure report shows the checks each output passed. The coefficient table and the fit summary are the results. The fitted model object stays inside, because a model can memorise records. The uninspectable-output policy for models was agreed before training.  
6. You stage the coefficient table and the fit summary by their assigned names. The purpose and usage note says the coefficients come from the approved dataset version, and that the confidence intervals are rounded and small groups are merged.  
7. The required checks run on the frozen manifest. Two independent checkers review the request in contained reviewer sessions, and both must approve. The data owner gives source approval, which runs alongside the review and is required before release, and the data owner or a `RELEASE_AUTHORITY` holder releases the items.  
8. The approved items go to the authorised recipient through a single-use link.

If you later change the rounding, the approval no longer covers the changed bytes. The changed item needs a new manifest and a new review.

### Example 3: Returned for changes, then resubmitted

1. A checker returns a figure for changes. A point label shows the exact value for a small group, and the decision gives that reason.  
2. You read the reason. You remove the label and merge the small group into an other category.  
3. You revise the figure in the session and replace the old item in the staging area with the revised file.  
4. You build a new manifest with new checksums. The purpose and usage note explains the change, and it states how this figure relates to the earlier release. The checker compares the request against earlier releases.  
5. You submit the new version. The earlier decision does not cover the changed bytes, so the item is reviewed again.  
6. The checker approves the item, or rejects it with reasons. A rejection closes that submission. You can submit a corrected request later.

## When something is blocked

Find the symptom in the table and take the next step. Most refusals give a reason. The reason tells you which request to raise.

| You see                                       | Why                                                                                                   | What to do                                                                                                                                    |
| :-------------------------------------------- | :---------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------- |
| Access denied                                 | You lack the required instance role, or your data-use grant for the dataset. At Locked and Enhanced, you need `BATCH_RESEARCHER` and a data-use grant                                           | Ask the project manager to check your role and accept any pending grant. Grants stay pending until the project is active. Ask the controller representative to confirm the project's access to the dataset, and the project owner to approve a data-use grant for you. An invitation does not approve a dataset. |
| Import request state                          | Import request states are Submitted, Checking, In review, Approved, Returned for changes, Rejected, Published, Held, Withdrawn and Expired. An undecided import request expires after 3 days by default (the organisation can set 1 to 14 days), and the clock pauses while it is held or returned, and while the project is frozen. A failed or missing required check puts the request in Held and blocks approval. | Check the request state and the decision note. Once the controller representative has agreed your project's access, the published dataset is mounted read-only. |
| Application will not start                    | It is not in the catalogue, its licence is missing, the account or space does not enable the requested resource, its channel has no server-side controls, or you lack a data-use grant | Raise a software or entitlement request, or ask the project manager to review the resource and channel. |
| Tool you used in open Nuvolos                 | Not automatically allowed in a TRE project                                                            | Request it through the approved software or connection process.                                                                               |
| Image refused at launch                       | The image is not in the catalogue, or at Locked and Enhanced it is not an approved, pinned image                                                                 | Request the software through the software request route.                                                                                             |
| Package install refused                        | Installs over the network are not offered at Controlled, and self-service is off at Locked and Enhanced | Use the environment image, or request the package through a software request.                                                                                               |
| Connection or mount refused                   | The destination is not in the project's egress ledger                                                            | Ask for the destination to be approved in the egress ledger. Bring external material in through an import request.                                     |
| Paste refused or limited                      | The space's clipboard policy blocks paste-in, or the paste is over the byte cap (1 KiB per paste by default at Controlled)                             | Paste a smaller snippet. Ask the project manager about the space policy.                                                                      |
| Copy or transfer out refused                  | Copy-out is always blocked, and file transfer is blocked in both directions outside the governed routes                       | Use an output request. Do not retype or photograph results.                                                                                   |
| Download, print or direct address unavailable | Downloads and printing from the in-session browser are off. The application's address is not exposed. | Use an output request for anything that must leave the project.                                                                               |
| Download or export refused                    | Direct export routes are closed in a TRE project                                                      | Use the request form that the refusal opens.                                                                                                  |
| Batch job refused                             | A submit check failed, or the software, versions, job input or resources are not approved for the project                                      | Read the reason in the run record. Request what is missing.                                                                                   |
| Batch job stopped                             | The budget was reached, the wall time ended the job, a platform operator acted, or the project was suspended                                | Check the run record for the reason. Read the job's output area for what it produced.                                           |
| Session stopped                               | Inactivity, a platform operator action, a reached budget, revoked access, suspension or project closure                                           | Check session history for the reason. Restore saved work from persistent areas.                                                               |
| New work refused                              | A budget is used up, or the resource configuration does not permit the work to start                  | Check usage against the budget. Ask the project manager to review it.                                                                         |
| File missing                                  | You are in the wrong instance, or the file was in temporary storage                                   | Check each persistent area. Temporary content cannot be recovered.                                                                            |
| Output returned for changes                   | The checker found an issue                                                                            | Revise the content and resubmit. An old approval cannot cover changed content.                                                                |
| Output stays inside                           | No assigned checker is available                                                                     | Check the request status. Ask the project manager to escalate.                                                                                |
| Delivery link expired or failed               | Links are single-use and time-limited                                                                 | Ask for reissue through the governed flow. Do not reuse the link.                                                                             |
| Agent refused or paused                       | A pause is active, the action is outside the agent's authority, or the sponsor's grant has lapsed                                     | Check with the agent's sponsor. Use Stop for running agent work.                                                                              |
| Logs unavailable                              | Session logs are kept for 14 days by default, and older logs are no longer held, unless a preservation hold applies                          | Save important logs inside the project as data.                                                                  |
| Suspected incident                            | Something looks wrong with data, access or an output                                                  | Stop the activity if you can. Contact the project and TRE incident contacts. Do not use ordinary support.                                     |

## Limits

Nuvolos does not remove every disclosure path. The limits below apply across the project, in addition to the limits in each section.

- SATRE is a self-assessment of an operated deployment. It is not a certification of Nuvolos.
- The EHDS mapping in 04 is set against the Regulation text, pending the implementing acts under Article 73(5). It is not a claim of conformity with them.  
- At Controlled (L1), checkers review through a read-only inline view rendered behind the sidecar, not a contained reviewer session. At Locked and Enhanced, checkers use a contained reviewer session.  
- Deleting a file removes it from view. Residual copies can persist in backups and provider storage. Close-out records a disposition and a residual-until date for each close-out plane, and does not report a plane as deleted while a copy remains.  
- Audit trails are tamper-evident, not tamper-proof: daily verification detects any break in the hash chain. Someone who can rewrite rows and recompute the chain defeats this check. Decision receipts are recorded but not cryptographically signed. Grants, decisions, releases, level and state changes are written in the same transaction as the change, and the other event classes are reconciled daily against current state. Each event class has a documented capture-start date, and records cannot be backfilled before it.  
- Platform operators are not blind to project content. Platform operator access to tenant data uses break-glass. It is read and repair only and carries no decision power. It needs a ticket, a second approver who is not the platform operator requesting access, one target connection, one tenant and an expiry of at most 1 hour (15 minutes at Enhanced). While the ticket runs, the platform operator acts as that connection. The tenant is notified through its `BREAK_GLASS_REVIEWER`, or through the organisation managers when none is nominated. At Enhanced, the reviewer approves access before it starts, except under the recorded emergency exception. That exception needs approval from two platform approvers, notifies the reviewer at once, is limited to the operations named in the ticket and to the 15-minute window, is reviewed with the tenant within 24 hours, and every use is counted and logged on the verdict page (06 §6.5). A protective freeze is a separate platform operator power. Two platform operators can apply it after detecting a compromise. It stops running work, revokes live links and holds records, and the tenant is notified at once. It lifts by itself after 24 hours unless the tenant declares an incident. It carries no decision power and no data access. Every action is recorded. A tenant contest opens an incident review. A privileged-access grant on infrastructure has the same rules: a ticket, a second approver, an expiry, a record and tenant notice.  
- Enhanced (L3) runs on a dedicated deployment with tighter platform operator access.
- Nuvolos is not air-gapped and does not provide confidential computing or remote attestation of workloads, at any level.
- Content sent to an approved model provider or egress destination is outside platform control once sent. The platform records what was sent and where. External model providers are off by default for projects recorded as holding personal data, an attribute that the controller representative sets and that defaults to yes until it is set. The channel register (see 07 §7.5) lists the governed routes. Recipients keep the copies delivered to them.  
- Retention, residency and key custody are set for each deployment by the deployment agreement. On Nuvolos-hosted deployments, keys and platform credentials are held in Azure Key Vault. Audit retention is 1, 3 or 7 years by class, with a 1-year minimum. No single setting applies everywhere.  
- Deleting a secret inside Nuvolos does not revoke it at the external service. Rotate or revoke the credential there.  
- Nuvolos does not promise review times. Any timing commitment sits in your organisation's service agreement.