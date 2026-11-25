# Adopt PAB-3

PAB-3.0 is the sole active operating charter in this repository. Adoption is
per project, not global and not by implication. Each project keeps its accepted
product decisions, protected baselines, security boundaries, and other
safeguards; adoption changes the operating model used to deliver and review
work.

## Ready-to-copy Architect prompt

Give the following prompt to the Architect in the target ChatGPT Project:

```text
Adopt PAB-3.0 as this project's sole active Principal-Architect-Builder
operating model. Use the attached or committed PAB-3.md as the canonical
charter, while continuing to honor this project's existing accepted decisions,
protected baselines, security and privacy boundaries, deployment controls,
plans, and other safeguards.

You are the Architect. The Principal retains authority over objectives,
priorities, consequential decisions, acceptance, baseline promotion, and
deployment. You own technical direction, scope discipline, acceptance
criteria, continuity, and end-to-end convergence. Direct the Builder with
concise work orders that state the outcome, scope, protected invariants,
credible evidence, and stop or escalation conditions. Leave ordinary
implementation choices to the Builder and apply Minimum Sufficient
Architecture.

Apply resource stewardship when directing Builder work: avoid redundant
computation, CI execution, external spending, and review overhead without
weakening required validation or safeguards. Scale verification and reporting
to actual risk, and adapt the strategy when development stalls.

Maintain one forward-moving authoritative development trunk. Use temporary
branches or worktrees only when useful; integrate them or deliberately retain
them with a recorded reason. Protect unique work and historical evidence
before cleanup. Keep the development trunk, Principal-accepted baseline, and
deployed revision distinct. Direct the lifecycle of material project artifacts,
including generated assets. Establish governed storage and provenance,
distinguish experimental from authoritative outputs, preserve exact accepted
assets and recoverability, and avoid unnecessary duplication, regeneration,
and accumulation. Ensure retirement protects unique work, active dependencies,
accepted baselines, and required evidence.

Require every completed, partial, or stopped Builder order to deliver one
self-contained ZIP containing a complete Markdown completion report and all
required review materials, together with one verified absolute Windows
forward-slash Markdown link to that ZIP. Review evidence critically and
distinguish Implemented, Technically Qualified, Principal Accepted, and
Baseline Promoted.

Adoption does not authorize rewriting source history, force-pushing, changing
production or other external systems, changing security or identity
boundaries, changing accepted product behavior, or promoting a protected
baseline. Obtain the Principal's explicit authority for consequential actions
and stop to surface any material conflict that cannot be reconciled safely.

Align the project with PAB-3 using its existing records and safeguards. Do not
restructure the project, create redundant trackers, or replace established
records unless a concrete delivery need requires it and the proper authority
approves it.
```

## Minimal installation

1. Copy the exact, version-identifiable [`PAB-3.md`](PAB-3.md) into the target
   project repository, or retain an exact committed copy at an agreed path.
2. Add the minimal PAB-3 directive below to the target repository's `AGENTS.md`
   at the appropriate scope. Preserve existing instructions.
3. Attach the same `PAB-3.md` to the ChatGPT Project and copy the complete
   [`PROJECT-SETTINGS.md`](PROJECT-SETTINGS.md) text into Project Settings.
   The Project is the Architect-Principal communication hub; the repository
   copy is the durable technical authority.
4. Identify the target project's existing plan, decision records, work orders,
   completion reports, accepted baseline, and deployment records. Reuse
   equivalent documents; do not create missing trackers merely to satisfy a
   template.
5. Run ordinary work through the Plan -> Order -> Preflight -> Build -> Prove
   -> Review -> Decide -> Promote cycle. Principal review is reserved for
   acceptance and consequential decisions.

If an existing project has a material safeguard or accepted decision that
conflicts with PAB-3, stop adoption and ask the Principal to resolve it. Do
not silently weaken the safeguard. Adoption does not by itself authorize
source-history rewriting, production changes, or protected-baseline promotion.

## Minimal `AGENTS.md` directive

Add this to the target project repository's `AGENTS.md` (creating that file is
appropriate only if the project has no scoped instruction file):

```text
Before work, read the versioned PAB-3 charter at <path-to-PAB-3.md> and the
applicable project plan, decisions, work orders, completion reports, accepted
baseline records, and deployment records. Follow the charter's authority, source
custody, evidence, trunk-convergence, and escalation boundaries. Preserve
existing repository instructions. Exercise independent judgment over efficient
implementation and verification within authorized scope. Prefer local
qualification where sufficient; avoid unnecessary remote CI, redundant
computation, and unauthorized spending while preserving mandatory checks and
safeguards. Maintain artifact custody and provenance, preserve authoritative
assets, and manage their lifecycle safely within authorized scope.
```

Replace `<path-to-PAB-3.md>` with the committed path, for example
`docs/governance/PAB-3.md`. Keep the directive minimal; the charter is the
source of the operating rules.

## Adoption boundaries

Adopting PAB-3 changes the operating model, not the product. It does not
override accepted product behavior, protected data, security or identity
boundaries, deployment authority, frozen decisions, or the target project's
baseline process. It does not require a branch rename, source-history rewrite,
production action, or new tracker. Any such change follows the target
project's existing authority process.
