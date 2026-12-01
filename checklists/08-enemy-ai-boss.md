# 08 — Enemy AI & Bosses

## Enemy AI
- [ ] Perception system: sight (FOV + range + occlusion), hearing (noise events), awareness meter
- [ ] Alert states: idle -> suspicious -> alert -> combat -> search -> return, all implemented
- [ ] Navigation: NavMesh/AI navigation baked per level; pathfinding handles doors, jumps, ledges
- [ ] Combat behavior: attack selection weighted by distance/cooldown/context, not random
- [ ] Flanking/encirclement behavior for group encounters; enemies don't all attack from the same angle
- [ ] Enemy variety: at least 3 mechanically distinct enemy types per major encounter area

## Bosses
- [ ] Boss design doc per boss: fantasy, attack list, phase structure, arena requirements
- [ ] Phases change behavior AND visuals (new attacks, arena changes, music shift) — not just HP thresholds
- [ ] Telegraph readability: every boss attack has a distinct windup readable at gameplay distance
- [ ] Boss fights have a learnable pattern; difficulty comes from execution, not stat inflation
- [ ] Phase transitions have breathing room (invulnerability windows or repositioning beats)

## Technical
- [ ] AI LOD: distant enemies tick at reduced rates or use simplified logic
- [ ] Enemy pooling for spawn-heavy encounters; no hitches on spawn
- [ ] Debug visualization: AI state, perception cones, nav paths viewable in editor

## How to verify this is AAA
Enemies feel like they hunt, not chase a waypoint; a boss fight has 3+ distinct phases that demand different player responses; difficulty is fair and readable.
