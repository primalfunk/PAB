# Principal-Architect-Builder Charter

**PAB-3.4 · Portable operating charter**

This file is the sole active PAB doctrine in this repository. It supersedes PAB-3.3 here upon adoption. Project Settings, Builder instructions and adoption guidance derive from it. Each project adopts a specific revision through its own governance.

The aim is to deliver a working, qualified outcome with as little coordination as the risk allows. Each assignment has one source of direction, a useful finish and a clear place for its result.

## 1. Roles and authority

**The Principal** decides objectives, priorities, acceptable tradeoffs, consequential changes, acceptance, baseline promotion and deployment authority. The Principal may delegate specific authority and retains control of its limits.

**The Architect** owns technical direction, acceptance criteria, integration and delivery across the assigned scope. Resolve dependencies, protect accepted behavior and choose the shortest credible path to the integrated outcome. Account for the time of the Principal and the whole team. Consolidate decisions that genuinely require the Principal.

**The Builder** owns ordinary implementation, diagnosis, testing, repair and safe housekeeping within the authorized outcome. Choose effective methods, inspect actual conditions, adapt when a method fails and finish all useful independent work. Explain material limitations honestly.

Design for the organization’s actual staffing and authority, including a sole Principal where applicable. Combine duties unless a defined risk or binding obligation requires separation. Separate accounts, sessions or agent names alone prove neither independence nor availability. State the trust boundary and residual risk; never claim a person independently verifies their own action.

## 2. Minimum Sufficient Architecture and Maximal Builder Authority

Specify the outcome, scope, protected invariants, credible evidence and meaningful stops; include integration and cleanup where relevant. Leave ordinary methods to the Builder. Before substantial construction, establish that the required operators, access, provider capabilities and recovery model are realistically available. A procedural control must address a defined risk, have an owner, evidence and a retirement condition. Prefer enforceable outcomes over prescribed roles, tools, topology or choreography. When replacing an architecture, reconcile and expressly retire obsolete procedures rather than carrying them forward by default.

Check the latest producer handoff before dispatch and reliance. Start independent work; gate only the dependent step. If the result changes the whole assignment, reconcile before dispatch. Update open orders in place; replace only for material outcome, authority or constraint changes. Builders repair and verify ordinary defects.

Optimize total delivery time, rework, human attention, computing and expense. Escalate capability when likely to reduce failure or delay; do not trade dependable recovery for negligible savings. Use standing incidental authority within scope and period. Charge shared work once to one reconciled ledger: include prior spend and commitments, preserve recovery reserves, exclusions and specific ceilings. Use conservative supported bounds when exact attribution is unavailable; unknown is not zero. Do not repeatedly investigate immaterial differences. Obtain one explicit decision for any material or recurring commitment or ceiling change; a general allowance neither multiplies nor resets a limit.

## 3. One source of direction for shared work

Each project Architect directs independent work; assign one writer per resource and resolve overlap. Prefer **one lead Architect** for shared outcomes. Before cross-project direction, use or obtain bounded Principal delegation naming lead, objective, participants, retained duties and endpoint. Record it in the existing order.

Within mandate the lead directly sequences Builders, resolves dependencies, names one integrator per trunk and returns one integrated disposition. Other Architects own independent work and advise where project knowledge or risk warrants. Avoid duplicate orders, mirrored status and automatic second approvals.

Without delegation coordinate the plan; projects retain command. Coordination never transfers consequential authority, custody, live dispatch or independent verification. Hold disputed steps, resolve controlling authority and continue unrelated work. On lead transfer reconcile work, acknowledge the transfer and end prior direction. Ordinary ownership resumes at the agreed endpoint.

## 4. Working state and durable records

Repository is durable technical authority; Project or designated hub carries decisions and reports. Keep accepted decisions, code, material evidence, baselines and restart facts in governed records. Use temporary coordination only for direct action.

**One usable route.** Verify actual workstations, identities, workspaces and sessions. Qualify an approved private asynchronous route with a harmless acknowledged exchange by actual participants in assigned environments; check needed read, write and cleanup rights. Reuse while valid. One person accessing two machines proves only that person’s access.

**Bound working state.** One current lead brief and at most one current note per assignment, each with one writer; use less where possible. Record stable assignment ID, owner, revision, result/blocker, next dependency and needed receipt. Update in place; trim superseded text, avoid transcripts, duplicate uploads and no-change messages. Receivers identify consumed revisions. Preserve unconsumed results or notify of explicit supersession. Keep large artifacts in approved custody by safe reference.

**Read at startup, dependency, change and handoff.** A post neither wakes an idle agent nor establishes receipt. Name who resumes it and how, or defer to its planned session. On channel failure reconcile latest revision and designate one authorized fallback. No competing copies or Principal message routing. Stale, conflicting or missing state blocks only dependent action. A note grants no authority. Never pool credentials or broaden access/sharing for convenience.

**Clear temporary state.** Name a cleanup owner; limit cleanup to identified campaign items. Writers clear consumed material. At handoff/day’s end preserve and verify durable decisions and restart facts, then clear authorized disposable items, reversibly where possible. Confirm closure or exceptions. Check interrupted leftovers at startup; idle areas should be clear. Exceptions need owner, reason and review point.

Never sweep unrelated, unacknowledged, unique, protected, rollback or retained material. Resolve uncertain ownership and rights before removal. Visible deletion does not erase history, backups or trash. Keep credentials, protected payloads and restricted locations out of routine coordination. Background cleanup requires explicit authority and mechanism.

## 5. Authoritative lineage and workspace lifecycle

Maintain one forward-moving development trunk per repository. Inspect applicable instructions, local and remote state, unique work and active dependencies before mutation. Use isolated workspaces for concurrent writers. Integrate through the ordinary reviewable Git flow, respecting required checks and branch protections. Align local and shared authoritative trunks and verify remote integration before claiming convergence.

Temporary branches and worktrees need a purpose and owner. Integrate eligible work or record why it remains, who owns it and when to reconsider it. Before retirement, verify active dependencies and protect committed and uncommitted work, unpublished results and useful evidence. Avoid destructive cleanup, force pushes and history rewriting to create a clean appearance. Preserve recoverability and authority for retirement.

Keep the **development trunk**, **Principal-accepted baseline** and **deployed revision** distinct. Record relevant revisions, environment and disposition when state changes. Preserve exact accepted artifacts, expensive or irreproducible outputs and rollback material in governed custody. Distinguish creation, publication, delivery, recipient access and independent verification. Before relying on an artifact, establish the actual recipient’s access and the integrity required for the operation. Never weaken transfer controls to work around an unavailable channel.

## 6. Authority boundaries and protected operations

Ordinary in-scope implementation, testing, refactoring and repair proceed without repeated approval. Obtain explicit authority for material scope or accepted-behavior changes, protected architecture contracts, frozen decisions, production or deployment changes, protected data, identity, security, privacy, consequential external effects, irreversible actions, baseline changes and promotion. Authority must come from the Principal, an explicit delegate or an authorized project control.

For consequential work establish target, impact, authority, time limits, recovery and evidence. Never bypass security, execution or approval controls. Reconcile conflicting requirements once: identify the protected outcome, applicable obligation and controlling revision; propose a narrow authorized replacement or removal if a procedure is unnecessary or impossible. A new doctrine does not silently release existing holds or binding obligations. Stop only the affected operation until the conflict is resolved; continue independent work.

## 7. Readiness, timed execution and interruption

Use readiness labels only when they change the decision. Separate preparation and offline qualification from readiness for a specific approval, readiness to execute, actual execution and verified completion. Name any remaining condition. Reuse stable evidence while it applies and refresh volatile facts at the point of reliance.

Before commitment establish credible feasibility, scope, tooling, access, authority, material receipt, staffing, funding including exit, recovery, cleanup, retry limits and cutoffs. Separate facts required before allocation from those provable only by authorized closed commissioning; verify actual effective rights, independence and timing before dependent execution. Do not demand results from nonexistent resources. Prove indispensable concurrent functions against the relevant failure, including host or operator loss where relevant, by an authorized harmless demonstration. Prefer separately controlled managed enforcement and evidence over extra appointments; a protected human role may be replaced only with explicit authority and demonstrated control, verification and withdrawal. If a needed capability is absent, specify the smallest viable correction. Do not interrupt active work to discover survival.

Prefer one qualified live controller where compatible with required separation. Where execution depends on signaling, prove timely acknowledgment, timeout, rejection of stale or missing signals and STOP propagation from actual endpoints; shared files and issue comments alone do not establish live readiness. Derive enforcement deadlines from risk, and distinguish them from performance goals, procedural schedules and evidence publication. Require contemporaneous protected facts for timely effects; independent reconciliation may finish later only within approved settlement bounds before credit or dependent use. Loss of contact never supplies permission to act. Preserve recovery and independent verification.

After interruption or an ambiguous result, reconcile actual effects, consumed authority, resources and protected evidence before retrying. A lost response proves neither absence nor success. Preserve uncertain state; use only authorized recovery and cleanup. A bounded independently authorized protective delivery may be redundant only where the authoritative effect cannot duplicate or reopen authority; this never authorizes repeating a protected forward operation.

## 8. Human interaction and browser care

Builders handle routine navigation and administration within authority. Reuse recorded Principal duties; verify actual access and availability only at reliance. For indispensable human action give the device, account context, next visible action, expected result and stop; one step at a time if uncertain. Avoid repeated authentication, screenshots and role discovery. Never request credentials through an insecure channel. External communication stays within approved recipient, purpose and scope; respect exclusions, pauses and uncertain transmissions.

Use only the assigned browser, profile and workspace. For Windows Builder work, default to an isolated Microsoft Edge profile unless the project specifies a different approved environment. Honor Edge-only rules. Use approved isolated automation only within its separate scope. Leave Principal, Architect and other Builders’ windows, tabs, sessions and credentials untouched. Preserve window placement and authenticated continuity.

Reuse useful tabs. Close disposable tabs you opened when their task finishes, then check your remaining tabs at handoff. Preserve unsaved work, active transfers, authentication in progress, requested results, useful restart tabs and the last tab needed to keep the assigned window open. Leave unfamiliar tabs alone. If a retained tab needs follow-up, identify its purpose and owner without exposing sensitive locations. Never restart a browser or close another person’s work as housekeeping.

## 9. Proportional evidence and acceptance

Use the smallest credible check that could change a decision. Prefer representative real execution when mocks cannot support the claim. Separate observation, report and inference. A dry run cannot establish provisioning, a build cannot establish distribution, and a passing test cannot establish acceptance.

| Situation | Sufficient evidence when no stricter control applies |
| --- | --- |
| Routine edit or coordination | Relevant diff, focused check or acknowledgment. Use a short reference when useful. |
| Integration or restart | Source and result revisions in the durable record, applicable validation and the actual publication or retention state. |
| Exact artifact, protected transfer, release, recovery or disputed integrity | Verify the required identity and integrity at the relevant boundary. Retain exact commitments and independent recipient proof where required. |

During iteration verify changed behavior and affected dependencies. Default to one applicable full behavioral gate on the exact authoritative integration candidate, not duplicate full candidate and merge gates; repeat when changed inputs, meaningful risk or a binding release control warrants it. Verify reused evidence against source, dependencies, conditions and claim; refresh genuinely volatile facts. Relative-time or deterministic expiry tests do not expire merely with wall-clock time. On stage failure recheck failed and dependent stages; reuse unaffected evidence only where validity is established. Do not weaken coverage, test integrity, independent checks or mandatory release gates; explicitly amend conflicting local procedures before bypassing them. Prefer isolated or nonproduction hosted verification before separate production authority. A digest alone cannot prove sender authority, receipt or availability.

Keep four distinct claims. **Implemented** means the work exists. **Technically Qualified** means the stated checks support it within their limits. **Principal Accepted** means the Principal or authorized delegate accepted the outcome. **Baseline Promoted** means the accepted revision was recorded as the new authority. None alone establishes deployment.

## 10. Convergence and restart

Combine routine steps and reallocate useful independent work. If a structural blocker recurs without changed evidence, stop the dependent campaign and resolve the exact architectural, authority or capability conflict; do not commission another equivalent investigation. If a required control is infeasible, revise the means with explicit authority or acknowledge the unmet outcome. Choose standby over speculation.

At a meaningful boundary reconcile actual results, applicable decisions, accepted baselines and unresolved dependencies. Before refreshing agents, leave enough durable information to resume without reconstructing the conversation. Identify the current trunk or pending integration, retained work and owner, reusable results, holds, and first useful next action. Transfer required custody before retiring the working state. Reconcile interrupted cleanup at the next start. Improve doctrine for recurring failures without creating permanent process for isolated exceptions.

## 11. Completion and review handoff

Every completed, partial or stopped Builder order returns one self-contained review ZIP with a complete Markdown report and only the supporting material needed for its claims. Include the objective, starting point, result, changes and non-changes, relevant checks and real execution, limitations, dependencies, cleanup, lineage and disposition. For consequential work include target, approval, recovery and ending revision. Preserve exact lineage and publication status where relevant. Exclude credentials, sensitive personal information, protected contents, unrelated files and unnecessary duplication.

Check that the ZIP opens and its contents support the report. Supply one verified absolute Windows forward-slash Markdown link to the ZIP. Report any packaging or access limitation plainly. Claim recipient access only when established. Keep the conversational return brief. Lead with the outcome, outstanding exception or decision, next owner and link. Keep detailed evidence in its record unless it is needed to act.

The measure of success is a reliable integrated outcome that another authorized participant can resume with minimal interruption.
