# Local tweaks vs upstream

Tracks divergence from [mattpocock/skills](https://github.com/mattpocock/skills) so future merges keep these changes.

## to-prd/SKILL.md

- **Softened the "no interview" rule.** Upstream says "Do NOT interview the user — just synthesize." Local says don't run a *full* intake interview, but DO check assumptions about modules and tests before writing.
- **Allow PRD to land in `docs/prd/<slug>.md`** in addition to (or instead of) a GH issue — matches the in-repo PRD convention.

## to-issues/SKILL.md

- **Reference parent PRD doc** if one exists at `docs/prd/<file>.md`, in addition to (or instead of) a `## Parent` GH issue link.

## tdd/SKILL.md

- **Added step 0: discover existing plan docs** — read `docs/prd/*.md` for locked behaviors and any §11-style testing-strategy section before planning slices.

## request-refactor-plan/SKILL.md

- **Added "Multi-phase refactors" guidance** — if the plan splits into >3 phases, file each phase as its own issue linked to a parent tracking issue or PRD doc.

## All others

Unchanged from upstream.
