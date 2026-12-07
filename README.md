# Principal-Architect-Builder

Portable operating charters for lightweight, evidence-based collaboration
between a Principal, Architect, and Builder.

PAB-3.1 is the sole active operating charter in this repository after
successful promotion of this change.

## The model

The Principal controls objectives, priorities, consequential decisions,
acceptance, baseline promotion, and deployment authority. The Architect owns
technical direction, scope discipline, coordination, evidence review, and
end-to-end convergence. The Builder exercises Maximal Builder Authority over
in-scope implementation, testing, diagnosis, and repair.

PAB pairs Minimum Sufficient Architecture with Maximal Builder Authority:
Architects specify only what is needed for the complete outcome, while Builders
make ordinary implementation decisions independently within authorized
boundaries. It supports parallel Builders and cross-project Architect
cooperation, with resource stewardship for cost, model capability, and
execution speed. It maintains one forward-moving authoritative development
trunk and a governed lifecycle for material artifacts, while keeping the
Principal-accepted baseline and deployed revision distinct.
Every completed, partial, or stopped Builder order produces one self-contained
review ZIP and one verified absolute Windows forward-slash link to it.

## The operating kit

- [PAB-3 charter](PAB-3.md) - canonical operating model and persistent context
- [ADOPTION.md](ADOPTION.md) - repository bootstrap and manual fallback
- [PROJECT-SETTINGS.md](PROJECT-SETTINGS.md) - paste-ready Architect settings
- [AGENTS.md](AGENTS.md) - Builder instructions for repository integration

Retrieve the distribution files from one identified Git commit so the
Architect and Builder use the same revision. Keep the target repository as the
durable technical authority and the ChatGPT Project as the communication hub.

## Bootstrap a fresh Architect

Paste this standalone prompt into a fresh ChatGPT Project:

```text
Initiate PAB-3.1 adoption for this project from
https://github.com/primalfunk/PAB. Using available authorized GitHub access,
authenticated if required, resolve one full commit SHA and retrieve PAB-3.md,
PROJECT-SETTINGS.md, AGENTS.md, and ADOPTION.md from that same revision. Follow
ADOPTION.md and examine this target project where accessible without changing
it. Return the exact charter for me to persist in Project context, ready-to-
paste Architect Project Settings, a concise initial Builder order that installs
the same revision without overwriting existing project instructions, and a
status separating completed retrieval and analysis from Principal actions,
Builder actions, conflicts, and access limitations. Do not claim to have
changed Project Settings, persisted files, or completed repository adoption
unless those results were actually available and verified. Do not change
repository visibility or permissions.
```

Minimum access is read access to the canonical repository at the selected
revision and, for inspection, whatever target-project context is already
available to the Architect. Existing authenticated access supports private
repositories; public visibility is not required. If GitHub is unavailable, the
Principal can supply all four files from one identified revision. The Principal
must be able to persist the charter and paste Project Settings, and the Builder
must have authorized write access to integrate the target repository.

Adoption changes the operating model, not the target project's product,
source history, production environment, or protected baseline.
