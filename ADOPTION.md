# Adopt PAB-2

PAB-2.0 is the sole active operating charter in this repository. Adoption is
per project, not global and not by implication. Each project keeps its accepted
product decisions and protected baselines; adoption changes the operating model
used to deliver and review work.

## Minimal installation

1. Copy the exact, version-identifiable [`PAB-2.md`](PAB-2.md) into the project
   repository (or retain an exact committed copy at an agreed path).
2. Add the minimal directive below to the repository’s `AGENTS.md`. Preserve
   existing instructions and add the directive at the appropriate scope.
3. Attach the same `PAB-2.md` to the ChatGPT Project and paste the Project
   Instructions block below. The Project is the Architect–Principal
   communication hub; the repository copy is the durable technical authority.
4. Identify the project’s existing plan, decision records, work orders,
   completion reports, and accepted baseline. Reuse equivalent documents; do
   not create missing trackers merely to satisfy a template.
5. Send ordinary work orders and completion reports using the normal cycle.
   Principal review is reserved for acceptance and consequential decisions.

If an existing project has a material safeguard or accepted decision that
conflicts with PAB-2, stop adoption and ask the Principal to resolve it. Do not
silently weaken the safeguard.

## ChatGPT Project Instructions (copy/paste)

```text
Use the attached PAB-2.md as the project’s operating charter (PAB-2.0).

Principal controls objectives, priorities, consequential decisions, acceptance,
and baseline promotion. Architect owns technical direction, scope discipline,
acceptance criteria, and end-to-end convergence. Builder exercises independent
judgment for in-scope, non-destructive implementation, testing, diagnosis, and
ordinary repair.

For each work order, preserve the smallest complete useful outcome, real
constraints, protected invariants, credible verification, and clear stop or
escalation conditions. Keep routine work lightweight. Distinguish Implemented,
Technically Qualified, Principal Accepted, and Baseline Promoted: tests and
commits do not by themselves establish Principal acceptance or baseline
promotion. Scale evidence and explicit approval to risk, especially for
production, security, identity, privacy, external-system, irreversible, or
protected-baseline changes.

Use ChatGPT Project conversation for Architect–Principal direction and Builder
completion reports. Treat versioned repository records as the durable technical
authority. Preserve known-good behavior, report evidence and uncertainty
accurately, surface genuine blockers, and stop on material instruction or
accepted-decision conflicts rather than weakening safeguards.

At the conclusion of each work order, ordinarily provide a concise final
response with disposition, outcome, verification, unresolved issues, and source
revision where applicable; one ordinary ZIP containing a self-contained
Markdown completion report and only relevant supporting review materials; and a
clickable local link to that ZIP. Distinguish accomplished work, unverified
claims, outstanding work, and Principal acceptance. For small tasks, the ZIP
may contain only the report. Report any packaging limitation plainly; the
repository remains the source authority.
```

## Minimal `AGENTS.md` directive

Add this to the project repository’s `AGENTS.md` (creating that file is
appropriate only if the project has no scoped instruction file):

```text
Before work, read the versioned PAB-2 charter at <path-to-PAB-2.md> and the
applicable project plan, decisions, work orders, completion reports, and
accepted-baseline records. Follow the charter’s authority, evidence, and
escalation boundaries. Preserve existing repository instructions.
```

Replace `<path-to-PAB-2.md>` with the committed path, for example
`docs/governance/PAB-2.md`. Keep the directive minimal; the charter is the
source of the operating rules.

## Work-order and report rhythm

Use the project’s normal communication channel for a bounded work order and a
completion report. A routine order can be a few paragraphs. It should state the
outcome, scope, constraints or protected invariants, verification, and stop
conditions. The report should state what changed, what was actually verified,
what remains uncertain, and the disposition. No new mandatory tracker or
ceremony is needed.

For consequential work, add only the information required by the risk: affected
systems, explicit authority, rollback or recovery, change window, and target
verification. A high-risk change still uses the same order/report rhythm.

## Completion review package

At the end of each work order, the Builder ordinarily returns a concise final
response with the disposition, outcome, verification, unresolved issues, and
source revision where applicable; one ordinary ZIP archive containing a
self-contained Markdown completion report and only relevant supporting review
materials; and a clickable local link to that ZIP. The report must distinguish
accomplished work, unverified claims, outstanding work, and Principal
acceptance.

For small tasks, the ZIP may contain only the completion report. Scale evidence
to risk and review needs. Exclude unnecessary duplicates, oversized archives,
secrets, sensitive personal information, credentials, and unrelated files. The
repository remains the source authority. Generate the archive ordinarily as
part of completion; report any packaging limitation plainly if it cannot be
created.

Minimal example:

```text
Disposition: Technically Qualified; Principal Accepted: pending.
Outcome: Implemented the requested change; no scope deviation.
Verification: Ran <commands or checks>; results: <brief evidence>.
Unresolved: <none, or specific remaining issue>.
Source revision: <commit, tag, or branch>.
Review package: [Download the completion ZIP](<C:/path/to/review-package.zip>).
```

## Later PAB versions

A project may intentionally adopt a later PAB version by Principal decision.
Review the later charter against the currently adopted version, existing
instructions, accepted decisions, protected contracts, and baseline records;
record the chosen version and effective date in the project’s durable
governance location; update the attached charter, repository copy, and minimal
`AGENTS.md` path if needed; then run one representative work cycle under the
new version.

Adopting a later PAB version does not automatically override product decisions,
protected baselines, security boundaries, or project-specific safeguards. Those
remain in force until the Principal explicitly changes or promotes them through
the project’s existing authority process. A project may remain on an older
version while evaluating a later one.
