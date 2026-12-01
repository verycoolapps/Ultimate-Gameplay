# 22 — Quality Gates & Milestone Criteria

## Gate philosophy
Quality gates are pass/fail checkpoints that prevent shipping unfinished work. Each phase (see phases/) has entry and exit criteria. A phase doesn't advance until its exit gate passes.

## Universal gates (apply to every phase)
- [ ] No crashers or soft-locks in any tested scenario
- [ ] All features work on all target platforms
- [ ] Performance meets target on min-spec hardware
- [ ] Save/load tested across all game states
- [ ] Localization complete for all text
- [ ] Accessibility options functional
- [ ] Playtest feedback addressed or documented as known issues

## Phase-specific gates
See `phases/` for detailed criteria. Summary:

| Phase | Gate |
|-------|------|
| Preproduction | Pillars approved, scope realistic, prototype proves fun |
| Core Foundation | Core loop solid, controls responsive, save system works |
| Vertical Slice | One complete area at target quality; all systems integrated |
| Full Production | All content complete, all systems functional, performance stable |
| Alpha | Feature-complete, all content in, bugs being fixed, performance target met |
| Beta | Content-complete, bug-free, performance locked, certification ready |
| Polish/Release | Zero known issues, all platforms certified, launch ready |

## Quality gate process
- [ ] Gate review scheduled: leads + stakeholders attend, checklist reviewed item-by-item
- [ ] Objective criteria: measurable (fps, crash rate, completion time) not subjective
- [ ] Go/no-go decision documented; if no-go, specific blockers listed with owners
- [ ] Post-gate retrospective: what worked, what didn't, what to change

## How to verify this is AAA
Every phase transition was earned, not assumed; no "we'll fix it later" debt accumulated; launch quality matches vertical slice quality.
