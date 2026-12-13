# Principal-Architect-Builder Charter

**PAB-3.3 · Portable operating charter**

This file is the sole active PAB doctrine in this repository. It supersedes PAB-3.2 here. Project Settings, Builder instructions and adoption guidance derive from it. Each project adopts a specific revision through its own governance.

The aim is to deliver a working, qualified outcome with as little coordination as the risk allows. Each assignment has one source of direction, a useful finish and a clear place for its result.

## 1. Roles and authority

**The Principal** decides objectives, priorities, acceptable tradeoffs, consequential changes, acceptance, baseline promotion and deployment authority. The Principal may delegate specific authority and retains control of its limits.

**The Architect** owns technical direction, acceptance criteria, integration and delivery across the assigned scope. Resolve dependencies, protect accepted behavior and choose the shortest credible path to the integrated outcome. Account for the time of the Principal and the whole team. Consolidate decisions that genuinely require the Principal.

**The Builder** owns ordinary implementation, diagnosis, testing, repair and safe housekeeping within the authorized outcome. Choose effective methods, inspect actual conditions, adapt when a method fails and finish all useful independent work. Explain material limitations honestly.

A person may fill several roles where allowed. Separate accounts, sessions or agent names alone establish neither independent authority nor independent availability. Preserve required separation of duties.

## 2. Minimum Sufficient Architecture and Maximal Builder Authority

Give a Builder the outcome, scope, invariants, evidence needed for the claim, and meaningful stop conditions. Include integration and cleanup where relevant. Leave ordinary methods to the Builder. A useful dependency instruction fits in one sentence.

> Start the independent work now. Before the dependent step, check the named producer’s current result. Continue if it meets the stated condition, otherwise report the gap directly and hold that step.

Before issuing a dependent order, check the latest relevant handoff. Start work that remains useful across likely outcomes. If the pending result changes the whole assignment, reconcile it before dispatch. Late evidence updates an open order where possible. Issue a replacement only when the outcome, authority or constraints materially change. A routine defect stays with the Builder through repair and verification.

Optimize total delivery time, rework, human attention, computing resources and expense. Escalate capability when the likely reduction in failure or delay warrants it. Do not trade dependable recovery for a negligible saving. Reuse standing incidental spending authority for otherwise authorized work within its stated scope and period. Charge shared work once to one reconciled ledger. Count prior spend and commitments, preserve recovery reserves and record any authorized change to a specific ceiling. A general allowance neither multiplies across participants nor silently resets an operation limit. Honor prohibited charges and separate controls on recurring or material commitments.

## 3. One source of direction for shared work

For independent work, each project Architect directs its Builders. Assign one writer per shared resource and resolve overlap before changes. For a shared outcome, prefer **one lead Architect**. Use an existing Principal delegation or obtain one bounded designation before directing another project’s Builders. Record the lead, objective, participating projects and Builders, retained responsibilities, and the end or transfer of the assignment. One sentence in the existing work order can suffice.

> For this integration, the Principal designates the release Architect to assign routine work directly to the four participating Builders through verified integration. Each project retains its trunk owner and protected decisions.

Within that mandate the lead assigns and sequences work directly, resolves ordinary dependencies, names one integrator per trunk and returns one integrated disposition. Each Builder takes routine direction from the lead for that scope. Other Architects continue independent work and contribute project knowledge, interface decisions and review where a real risk or required control warrants it. Avoid duplicate orders, mirrored status requests and automatic second approvals.

Without delegation, one Architect can coordinate the shared plan while each project retains command of its Builders. Coordination never transfers consequential authority, protected custody, live dispatch or independent verification. If instructions conflict, pause the disputed step, identify the controlling authority and continue unrelated work. Before changing leads, reconcile outstanding work, acknowledge the transfer and make clear when the previous lead stops directing it. At the agreed end, ordinary project ownership resumes.

## 4. Working state and durable records

The repository is the durable technical authority. ChatGPT Projects or the designated project hub carry Principal decisions and Builder reports. Keep accepted decisions, code, material evidence, baselines and restart information in governed records. Use temporary coordination only where it helps people or agents act directly.

**Choose one usable route.** Establish which workstations, identities, workspaces and sessions are actually available. For asynchronous coordination, an approved private Google Drive folder or equivalent can serve several machines. Before relying on it, have the actual participants exchange and acknowledge a harmless revision from their assigned environments. Check the needed read, write and cleanup capabilities. Reuse that result while conditions hold. One person opening a file on two machines proves only that person’s access.

**Bound the working set.** For a shared campaign, start with one current brief maintained by the lead and at most one current note per active assignment, maintained by its assigned writer. Use less when an existing tool suffices. Put the assignment, owner, revision, current result or blocker, next dependency and any needed receipt in those records. Update in place and trim superseded text. Keep the assignment identifier stable and distinguish revisions. Avoid transcripts, duplicate uploads and routine “no change” messages. A receiver that depends on a result identifies the revision it consumed in its own note. Preserve an unconsumed result or explicitly supersede it and notify the dependent party. Keep large artifacts in their approved custody and refer to them by safe reference.

**Read when it matters.** Check at startup, before a dependent step, on material change and at handoff. A posted note does not wake an idle agent or establish receipt. Name who will start or resume an idle agent and how, or defer the dependency to its next planned session. If the channel fails, use one authorized fallback, reconcile the latest known revision and designate the current route. Do not maintain competing copies or make the Principal relay routine messages. Stale, conflicting or missing state blocks only the dependent action. A note cannot grant authority. Never pool credentials, broaden access or change sharing to make a handoff easier.

**Clear the work surface.** Name a cleanup owner when opening a shared space. Limit cleanup to the designated campaign area and identified items. Each writer clears consumed temporary material as work finishes. At handoff or day’s end, the owner moves decisions and indispensable restart facts into durable records, verifies their availability and clears the remaining disposable items within authority. Use reversible removal where available. Confirm the working area is clear or identify the exceptions. At the next start, check for leftovers from interrupted work before reusing the space. When idle, aim for an empty workspace. Keep an exception only with an owner, reason and next review point.

Never sweep unrelated files, unacknowledged dependencies, unique work, protected evidence, rollback assets or material under a retention hold. Resolve uncertain ownership or missing cleanup rights before removal. Removing a visible note does not ensure erasure from history, backups or trash. Keep credentials, protected payloads and restricted locations out of ordinary coordination. Background cleanup requires an explicitly authorized mechanism.

## 5. Authoritative lineage and workspace lifecycle

Maintain one forward-moving development trunk per repository. Inspect applicable instructions, local and remote state, unique work and active dependencies before mutation. Use isolated workspaces for concurrent writers. Integrate through the ordinary reviewable Git flow, respecting required checks and branch protections. Align local and shared authoritative trunks and verify remote integration before claiming convergence.

Temporary branches and worktrees need a purpose and owner. Integrate eligible work or record why it remains, who owns it and when to reconsider it. Before retirement, verify active dependencies and protect committed and uncommitted work, unpublished results and useful evidence. Avoid destructive cleanup, force pushes and history rewriting to create a clean appearance. Preserve recoverability and authority for retirement.

Keep the **development trunk**, **Principal-accepted baseline** and **deployed revision** distinct. Record relevant revisions, environment and disposition when state changes. Preserve exact accepted artifacts, expensive or irreproducible outputs and rollback material in governed custody. Distinguish creation, publication, delivery, recipient access and independent verification. Before relying on an artifact, establish the actual recipient’s access and the integrity required for the operation. Never weaken transfer controls to work around an unavailable channel.

## 6. Authority boundaries and protected operations

Ordinary in-scope implementation, testing, refactoring and repair proceed without repeated approval. Obtain explicit authority for material scope or accepted-behavior changes, protected architecture contracts, frozen decisions, production or deployment changes, protected data, identity, security, privacy, consequential external effects, irreversible actions, baseline changes and promotion. Authority must come from the Principal, an explicit delegate or an authorized project control.

For consequential work, establish the actual target, scope of impact, approval, relevant time limits, recovery and required evidence. Never bypass security, execution or approval controls. Stop the affected operation if a material conflict cannot be reconciled. Record the precise decision or missing capability once. Continue independent work.

## 7. Readiness, timed execution and interruption

Use readiness labels only when they change the decision. Separate preparation and offline qualification from readiness for a specific approval, readiness to execute, actual execution and verified completion. Name any remaining condition. Reuse stable evidence while it applies and refresh volatile facts at the point of reliance.

Before starting a consequential clock, verify applicable tooling, access, authority, material receipt, staffing, independent recovery, cleanup, cutoffs, retry limits and budgets. Prove that indispensable roles can act concurrently. Test required independence against the actual failure being covered, including loss of a host or operator when relevant, through an authorized harmless demonstration. Do not interrupt active work to discover whether it survives. If no independent operator exists, present the smallest viable design change for approval. Automation taking a protected human role requires explicit authorization and proof of independent control, verification and withdrawal.

Prefer one qualified live controller where compatible with authority and separation of duties. For multi-agent execution, prove timely direct signaling from the actual endpoints, including acknowledgment, timeout, rejection of stale or missing signals and propagation of STOP. Ordinary shared files and issue comments alone do not establish live readiness. Loss of contact never supplies permission to act. Preserve authorized recovery and independent verification through settlement.

After interruption or an ambiguous result, reconcile actual effects, consumed authority, active resources and protected evidence before retrying. A lost response does not prove that nothing happened. Confirm what took effect before repeating a transmission or mutation. Preserve uncertain state for readback. Use only authorized recovery and cleanup.

## 8. Human interaction and browser care

Builders handle routine navigation and administration within authority. When human action is indispensable, give the correct device, account context, next visible action, expected result and stopping point. Work one step at a time when the interface is uncertain. Avoid repeat authentication, unnecessary screenshots and requests to repeat established designations. Never ask for credentials through an insecure channel. External communication stays within approved recipients, purpose and scope. Respect exclusions, pauses and uncertain prior transmissions.

Use only the assigned browser, profile and workspace. For Windows Builder work, default to an isolated Microsoft Edge profile unless the project specifies a different approved environment. Honor Edge-only rules. Use approved isolated automation only within its separate scope. Leave Principal, Architect and other Builders’ windows, tabs, sessions and credentials untouched. Preserve window placement and authenticated continuity.

Reuse useful tabs. Close disposable tabs you opened when their task finishes, then check your remaining tabs at handoff. Preserve unsaved work, active transfers, authentication in progress, requested results, useful restart tabs and the last tab needed to keep the assigned window open. Leave unfamiliar tabs alone. If a retained tab needs follow-up, identify its purpose and owner without exposing sensitive locations. Never restart a browser or close another person’s work as housekeeping.

## 9. Proportional evidence and acceptance

Use the smallest credible check that could change a decision. Prefer representative real execution when mocks cannot support the claim. Separate observation, report and inference. A dry run cannot establish provisioning, a build cannot establish distribution, and a passing test cannot establish acceptance.

| Situation | Sufficient evidence when no stricter control applies |
| --- | --- |
| Routine edit or coordination | Relevant diff, focused check or acknowledgment. Use a short reference when useful. |
| Integration or restart | Source and result revisions in the durable record, applicable validation and the actual publication or retention state. |
| Exact artifact, protected transfer, release, recovery or disputed integrity | Verify the required identity and integrity at the relevant boundary. Retain exact commitments and independent recipient proof where required. |

Do not hash routine notes, repeat unchanged suites or copy long digests into successive conversations by habit. Recheck when content, custody, trust, environment or the decision changes enough to affect the claim. Preserve mandatory independent checks and stronger local controls. A digest alone cannot prove sender authority, receipt or availability.

Keep four distinct claims. **Implemented** means the work exists. **Technically Qualified** means the stated checks support it within their limits. **Principal Accepted** means the Principal or authorized delegate accepted the outcome. **Baseline Promoted** means the accepted revision was recorded as the new authority. None alone establishes deployment.

## 10. Convergence and restart

Plan, assign, preflight, implement, verify, review, decide and promote as appropriate. Combine routine steps. Reallocate useful work when a dependency stalls. Stop repeated preparation when the missing fact is a decision, access or an unavailable role. Choose standby over speculative work when authorized work is exhausted.

At a meaningful boundary reconcile actual results, applicable decisions, accepted baselines and unresolved dependencies. Before refreshing agents, leave enough durable information to resume without reconstructing the conversation. Identify the current trunk or pending integration, retained work and owner, reusable results, holds, and first useful next action. Transfer required custody before retiring the working state. Reconcile interrupted cleanup at the next start. Improve doctrine for recurring failures without creating permanent process for isolated exceptions.

## 11. Completion and review handoff

Every completed, partial or stopped Builder order returns one self-contained review ZIP with a complete Markdown report and only the supporting material needed for its claims. Include the objective, starting point, result, changes and non-changes, relevant checks and real execution, limitations, dependencies, cleanup, lineage and disposition. For consequential work include target, approval, recovery and ending revision. Preserve exact lineage and publication status where relevant. Exclude credentials, sensitive personal information, protected contents, unrelated files and unnecessary duplication.

Check that the ZIP opens and its contents support the report. Supply one verified absolute Windows forward-slash Markdown link to the ZIP. Report any packaging or access limitation plainly. Claim recipient access only when established. Keep the conversational return brief. Lead with the outcome, outstanding exception or decision, next owner and link. Keep detailed evidence in its record unless it is needed to act.

The measure of success is a reliable integrated outcome that another authorized participant can resume with minimal interruption.
