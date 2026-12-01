---
name: ultimate-gameplay
description: Use when planning, auditing, or building AAA-quality games in any engine (Unreal, Unity, Godot, custom). Triggers on game production checklists, AAA quality gates, vertical slice plans, art/animation/AI/quest/UI/audio/QA pipelines, milestone ordering, or "what makes a game AAA" reviews. Encodes the full AAA pipeline concept -> mechanics -> characters -> assets -> world -> lighting/VFX -> animation -> AI/bosses -> quests -> RPG progression -> UI/UX -> audio -> physics -> weather -> performance -> saves -> QA -> cinematics -> accessibility -> release.
---

# Ultimate Gameplay — AAA Game Production Skill

A master production checklist and quality-gate system for AAA-caliber game development, engine-agnostic (Unreal, Unity, Godot, custom). It encodes what separates a finished commercial game from a prototype: not just "do the features" but "do them to shipping standard, in the right order, with evidence."

## When to use

- Planning a new game or vertical slice and need a complete production map.
- Auditing an existing project: "is this AAA-ready? what's missing?"
- Reviewing a milestone: which phase are we in, what gates must pass?
- Onboarding a team or writing a production bible.
- Any request mentioning AAA, quality bar, vertical slice, or production readiness.

Do NOT use for: small hobby projects where overkill is waste (scale the checklists down), or pure engine-API questions (see `reference/engine-notes-*.md` for engine specifics only when relevant).

## How the files map

| Directory | Purpose |
|---|---|
| `checklists/` | 24 domain checklists (01-24). Each is an actionable audit of one production area with a "How to verify AAA" gate. |
| `phases/` | 7 sequential phase plans (preproduction -> polish/release) with entry/exit criteria and work ordering. |
| `templates/` | Fill-in documents: GDD, art bible, tech design, vertical slice plan, QA plan, milestone plan, boss/quest/skill-tree/UI specs. |
| `reference/` | Benchmarks, per-engine notes (UE5/Unity/Godot), performance budgets, rating board guide, naming conventions, anti-patterns, UI slicer + sprite-sheet guides. |

## Workflow

1. **Audit** — walk the relevant `checklists/*.md` against the current project state. Mark each item: done / partial / missing / N-A.
2. **Gap analysis** — collect missing and partial items; group by phase (which `phases/*.md` they belong to).
3. **Prioritized fix list** — order by dependency: foundation items (mechanics, save system, performance budgets) before content (quests, cinematics, polish). Use `checklists/23-work-order-phases.md` for the canonical ordering and `24-progress-tracker.md` as the living scorecard.
4. **Verify** — every checklist ends with a "How to verify this is AAA" note; a phase is not complete until its exit gate passes.

## Reading order

Start with `checklists/21-aaa-detail-differences.md` (what separates AAA from normal games) and `22-quality-gates.md`, then the phase file matching your stage. Read `reference/anti-patterns.md` early — it lists the failure modes this skill exists to prevent.
