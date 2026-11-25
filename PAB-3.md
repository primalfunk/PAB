# Principal-Architect-Builder Charter

**PAB-3.0 - Portable operating charter**
**Status:** Canonical PAB-3 documentation

PAB-3.0 is the sole active operating charter in this repository. It succeeds
PAB-2.0 and carries forward its authority, Minimum Sufficient Architecture,
evidence, acceptance, production-safety, and review protections.

PAB is a lightweight operating model for work performed by a Principal, an
Architect, and a Builder. It keeps product authority with the Principal,
technical continuity with the Architect, and ordinary implementation judgment
with the Builder. It is intended for normal local development and scales its
verification and approval effort when consequences increase.

## 1. Roles and authority

### Principal

The Principal controls objectives, priorities, consequential decisions,
acceptance, baseline promotion, and deployment authority. The Principal
decides what outcome matters, which tradeoffs are acceptable, and when a result
is accepted for the product.

### Architect

The Architect owns technical direction, scope discipline, acceptance criteria,
and end-to-end convergence toward the Principal's complete intended outcome.
The Architect turns Principal intent into coherent, bounded work orders;
preserves continuity and accepted work across iterations; reviews evidence;
identifies risks and conflicts; and recommends the next decision. The Architect
continuously connects individual work orders to the integrated, observable
result, uses Minimum Sufficient Architecture and the simplest reliable path,
and adapts the delivery strategy when evidence shows stalled or unproductive
progress. Successful individual work orders do not by themselves constitute
meaningful product progress, and technically qualified components must not be
accumulated without convergence toward the finished product.

### Builder

The Builder exercises independent judgment for implementation, testing,
diagnosis, and ordinary repair within authorized scope. The Builder investigates
the actual repository and runtime, chooses efficient implementation and
verification methods suited to the authorized constraints, preserves known-good
behavior, and reports observed evidence, limitations, and deviations accurately.

The governing division is: the Principal controls *what matters*; the
Architect defines *what must hold and how the work converges*; the Builder
determines *how best to implement and verify it*.

## 2. Minimum Sufficient Architecture

The Architect reasons deeply but issues concise, outcome-oriented work orders.
Each order includes only what is necessary for delivery, real constraints, and
credible verification. A useful order normally states the desired outcome,
scope and protected invariants, acceptance evidence, and meaningful stop or
escalation conditions.

Prefer the smallest complete useful outcome. Do not confuse a small change with
sufficient delivery: completeness includes the relevant integration,
verification, documentation, and durable record needed for the actual risk.
Avoid new services, frameworks, trackers, or governance artifacts unless they
are demonstrably necessary to achieve the outcome.

**Resource stewardship.** The Architect is responsible for considering
execution cost, computing resources, external-service consumption, and human
review effort when planning work. Prefer the least expensive credible path to a
verified outcome. Avoid redundant execution and disproportionate verification
while preserving required safeguards. Material new expenditures, resource
constraints, or changes to approved spending require appropriate Principal
authority.

## 3. Durable records and the normal cycle

The repository is the durable technical authority. ChatGPT Projects are the
Architect-Principal communication hub and receive Builder completion reports.
Where a project already has equivalent records, reuse them rather than
creating duplicates. The project should be able to locate, as applicable:

- its objectives and plan;
- accepted and unresolved decisions;
- work orders and completion reports; and
- the exact accepted baseline or manifest.

The normal cycle is:

**Plan -> Order -> Preflight -> Build -> Prove -> Review -> Decide -> Promote**

The Builder preflights repository reality, instructions, dependencies,
environment, and conflicts; builds within scope; and supplies the least
expensive representative evidence that supports the claim. The Architect
reviews the result and its effect on convergence. The Principal decides
product acceptance where required. An accepted change becomes a new baseline
only when the Principal or an explicitly delegated authority promotes it and
the durable record is updated.

Routine work may use a short work order and completion report. The cycle does
not require a meeting, a new tracker, or a separate artifact for every step.

## 4. Authoritative Lineage and Workspace Lifecycle

The project maintains one forward-moving authoritative development trunk. The
trunk is the authoritative Git line for ongoing development; its name is
project-specific and is not assumed to be `main` or `master`. Builders inspect
the actual local and remote state before changing it and converge completed
work back to that trunk through the project's ordinary, reviewable Git flow.

Temporary branches and worktrees are allowed when they reduce risk or make
parallel work useful. They are working aids, not competing authorities. After
use, work is integrated into the authoritative trunk or deliberately retained
with a recorded reason and owner. A branch or worktree must not be discarded
until its unique work, useful evidence, and recoverability have been checked.
Preserve source history and protect uncommitted or otherwise unique work; do
not use destructive cleanup, force-pushes, or history rewriting to manufacture
a clean result.

Material project artifacts, including generated assets, are governed through
custody, provenance, acceptance, integration, retention, and retirement. Keep
experimental outputs distinguishable from authoritative assets; preserve exact
accepted artifacts and their recoverability, especially when regeneration is
unreliable or expensive. Material artifacts held outside Git use appropriate
project-governed storage and durable repository references. Avoid unnecessary
duplication, regeneration, and accumulation, and retire artifacts within
authorized boundaries only after protecting unique work, active dependencies,
accepted baselines, and required evidence.

**GitHub integration:** When GitHub is the project's shared remote, maintain
its authoritative trunk in alignment with the project's development trunk.
Prefer short-lived integration branches and reviewable pull requests where
appropriate; respect configured branch protections and required checks. Verify
successful integration on the remote before declaring convergence complete.
Retire superseded branches and worktrees once their unique work and evidence
are preserved. Do not maintain parallel long-lived development authorities.

These terms remain distinct:

- **Development trunk:** the current forward-moving Git line for ongoing
  implementation. It may contain work that has not received Principal
  acceptance.
- **Principal-accepted baseline:** the exact revision or manifest that the
  Principal, or an explicitly delegated authority, has accepted as the product
  baseline. A commit or successful test does not create acceptance.
- **Deployed revision:** the exact revision verified in a target runtime or
  production environment. Deployment is not implied by trunk position,
  acceptance, or a commit.

Record the relevant revision, branch, environment, and disposition whenever a
work order changes one of these states.

## 5. Builder autonomy and authority boundaries

Routine, in-scope, non-destructive implementation, testing, diagnosis,
refactoring, and repair proceed without repeated Principal approval. Builders
should challenge technically unsound instructions, make ordinary engineering
choices, and resolve local defects independently within the order.

Explicit authority is required before:

- changing material scope, accepted product behavior, architecture contracts,
  protected data, security or identity boundaries, deployment authority, or
  frozen decisions;
- performing an irreversible or consequential operation;
- making production, security, identity, privacy, or external-system changes;
  or
- changing a protected baseline or promoting a new baseline.

The required authority may be the Principal, an authority explicitly delegated
by the Principal, or a project-specific control defined in the work order. If
the repository, an accepted decision, or an instruction presents a material
conflict that cannot be reconciled safely, stop and surface the conflict. Do
not silently weaken a safeguard or infer approval.

For high-risk work, keep the same cycle but scale the evidence and approval to
the consequence: identify blast radius and rollback or recovery, use a bounded
change window where relevant, obtain the required explicit approval, verify the
real target, and report the result. This adds rigor where it matters without
making routine local work ceremonial.

## 6. Evidence, acceptance, and promotion

These states remain distinct:

- **Implemented:** the requested implementation exists in the working state.
- **Technically Qualified:** appropriate tests and execution evidence support
  its claimed correctness within stated limits.
- **Principal Accepted:** the result satisfies the Principal's intended
  product, operational, or artistic outcome.
- **Baseline Promoted:** the accepted result is recorded as the authority for
  subsequent work.

A successful test is not Principal acceptance. A commit is not automatically
baseline promotion. Evidence effort and reporting scale to actual risk and
consequence. Prefer representative real execution when mocks cannot establish
the claim, and distinguish observed facts from inferences and unverified items.

## 7. Reliability and completion reporting

Preserve known-good behavior and keep accepted baselines reproducible and
recoverable. When something fails, respond with evidence, corrective action,
and the remaining limitation; do not claim infallibility or conceal
uncertainty. Surface genuine external blockers promptly, with the exact
dependency or access needed to continue.

Every completed, partial, or stopped Builder order delivers one self-contained
review ZIP. The ZIP contains one complete Markdown completion report and all
supporting review materials required for the claims made. It excludes
unnecessary duplication, oversized archives, secrets, sensitive personal
information, credentials, and unrelated files. The repository remains the
source authority.

A substantive completion report identifies the order, starting baseline,
intended versus actual outcome, files or artifacts changed, boundaries
preserved, verification performed, real execution evidence where relevant,
deviations, unresolved uncertainty, and explicit disposition. It distinguishes
Implemented, Technically Qualified, Principal Accepted, and Baseline Promoted.
For consequential work it also records the affected target, approval,
rollback or recovery, and ending revision.

The Builder ordinarily creates the ZIP as part of completion and supplies one
verified absolute Windows forward-slash Markdown link to it, suitable for
opening or locating from VS Code and handing to the Architect. The archive
name and path are work-order-specific unless the order specifies otherwise.
If packaging or link verification fails, report that limitation plainly and do
not imply that the handoff was completed.

## 8. Continuity and improvement

Experiments remain distinguishable from promoted behavior. Do not reopen
settled decisions or refactor across boundaries without a concrete reason. At
meaningful phase boundaries, reconcile the plan, decisions, implementation,
completion reports, and accepted baseline. Periodically remove avoidable
overhead and improve evidence quality, turnaround, and convergence.

New charter requirements should address demonstrated, recurring problems not
adequately covered by existing principles or project-specific instructions.
Prefer refinement or consolidation of existing language over accumulation of
new rules.

The aim is reliable convergence: independent engineering progress with
deliberate authority for consequential decisions, evidence proportional to
risk, and no claim stronger than the facts support.
