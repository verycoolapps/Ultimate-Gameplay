# 07 — Animation

## Locomotion
- [ ] Locomotion state machine: idle, walk, jog, sprint, crouch, jump, fall, land — all blended, none popping
- [ ] Foot IK or ground alignment enabled; feet never float or sink on uneven terrain
- [ ] Turn-in-place and start/stop transitions blended (no skating, no teleport)
- [ ] Traversal animations (vault, climb, mantling) exist for every traversal verb the level design uses

## Combat animation
- [ ] Attack animations have startup/active/recovery frames documented; cancel windows match gameplay
- [ ] Hit reactions, knockdowns, death animations tiered by damage type
- [ ] Locomotion-attack blends (attack while moving) handled, not just root-motion attacks
- [ ] Animation-driven vs code-driven motion decided per system and consistent

## Facial & secondary
- [ ] Facial animation: blendshapes or bone-based; dialogue lip-sync present for voiced lines
- [ ] Secondary motion: cloth, hair, capes simulated or hand-animated with follow-through
- [ ] Idle animations have variation (breathing, weight shifts, look-ats) — no statue NPCs

## Technical
- [ ] Animation compression settings per platform; retargeting pipeline documented if shared rigs
- [ ] Root motion vs in-place convention documented and applied consistently
- [ ] Animation budget per frame audited (Profiler); LOD'd or culled animations for distant NPCs

## How to verify this is AAA
Characters never skate, feet plant correctly on slopes and stairs, combat flows like a fighting game, and idle NPCs feel alive in a crowded scene.
