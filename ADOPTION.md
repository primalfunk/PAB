# Adopt PAB-3

The canonical distribution is
[https://github.com/primalfunk/PAB](https://github.com/primalfunk/PAB).
PAB-3.0 is the sole active operating charter in that repository. Adoption is
project-specific and preserves the target project's existing instructions,
accepted decisions, safeguards, baselines, and authoritative lineage.

## Repository bootstrap

A fresh Architect should:

1. Use available authorized GitHub access to resolve one full Git commit SHA
   in the canonical repository. From that same revision, retrieve `PAB-3.md`,
   `PROJECT-SETTINGS.md`, `AGENTS.md`, and this `ADOPTION.md`. Do not combine
   files from different revisions or rely on a moving branch name as the
   durable identifier.
2. Examine the target project where accessible before proposing changes.
   Locate its applicable instructions, accepted decisions, safeguards,
   development trunk, accepted baseline, and relevant records. Preserve them
   and report anything that cannot be inspected.
3. Prepare the Architect handoff below and a concise initial Builder order
   based on the template in this rider.
4. Label each step as completed, awaiting Principal action, awaiting Builder
   action, or blocked by access or conflict. Do not infer completion from a
   prepared prompt or from access to the canonical repository.

Authenticated read access is sufficient for a private repository; public
visibility is not required. Adoption must not change repository visibility,
permissions, or authentication policy.

## Architect handoff

Give the Principal:

- the canonical repository URL and full selected commit SHA;
- the exact `PROJECT-SETTINGS.md` text, ready to paste into Architect Project
  Settings;
- the exact `PAB-3.md`, ready for the Principal to attach or otherwise retain
  as persistent Project context;
- a target-aware initial Builder order that installs the same identified PAB
  revision; and
- a concise status and limitations report, including inaccessible target
  records, unresolved conflicts, and any source file not independently
  retrieved.

The Architect prepares these materials but must not claim to have changed its
own Project Settings, persisted Project files, or changed the target repository
unless the action and resulting state were actually available and verified.

## Initial Builder order template

Customize only the target-specific details and the selected full revision:

```text
Adopt PAB-3.0 in this repository from
https://github.com/primalfunk/PAB at commit <full-commit-sha>.

Before editing, inspect the actual repository, applicable instructions,
accepted decisions and safeguards, current development trunk, remote state,
and unique work. Report any material conflict or access limitation.

Using existing authorized access, retrieve PAB-3.md and AGENTS.md from that
exact canonical revision. Place the exact PAB-3.md at the target repository
root. Integrate the canonical Builder instructions into the applicable
AGENTS.md without overwriting or weakening existing project-specific
instructions; if no AGENTS.md exists, create it from the canonical file.

Verify the two source files came from the identified revision, review the
resulting instruction scope and documentation links, and use the target
project's ordinary reviewable Git flow. Do not change repository visibility,
permissions, product behavior, production systems, protected baselines, or
source history as part of adoption. Stop on an unreconciled material conflict.
Follow the adopted charter for evidence and completion reporting.
```

The Builder's completion evidence establishes what was installed. A prepared
order alone does not establish repository adoption.

## Manual fallback

If the Architect or Builder cannot access GitHub, the Principal may provide
exact copies of `PAB-3.md`, `PROJECT-SETTINGS.md`, `AGENTS.md`, and
`ADOPTION.md` from one identified canonical commit. Use the same handoff and
Builder order, record that retrieval was Principal-supplied, and report any
provenance that could not be independently verified. The Principal still
pastes Project Settings and persists the charter context; the Builder still
integrates the repository files and returns evidence.

Adoption is not complete merely because these materials were prepared. The
Principal decides whether to persist the Architect context and resolve any
consequential conflict; the Builder performs and proves repository integration.
