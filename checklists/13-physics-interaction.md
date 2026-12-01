# 13 — Physics & Interaction

## Core physics
- [ ] Physics engine configured: gravity, timestep, solver iterations tuned for gameplay feel
- [ ] Rigid body dynamics for debris, destruction, physics props — bounded and performant
- [ ] Character controller physics: slope limits, step height, capsule size tuned per character
- [ ] Vehicle/physics-object controls (if applicable) feel weighty and responsive

## Destruction & interaction
- [ ] Destructible environment: pre-fractured or runtime fracture, debris cleanup pooled
- [ ] Interactive objects: doors, levers, switches, pickups — all have physics + feedback + sound
- [ ] Physics puzzles (if any) solvable and fair; no pixel-perfect physics exploits required

## Environmental interaction
- [ ] Player can interact with world: climb, vault, mantle, swim, crouch through gaps
- [ ] Interaction system unified: one prompt style, consistent range, priority ordering
- [ ] Physics-based traversal (swinging, climbing) feels responsive, not floaty

## Technical
- [ ] Physics LOD: distant objects simplified or frozen; sleeping bodies managed
- [ ] Deterministic physics for replay/spectator modes (if applicable)
- [ ] Physics debug view: colliders, joints, forces visualizable in editor

## How to verify this is AAA
Objects react believably when shot/pushed/exploded; the world feels physically present; traversal is smooth and forgiving.
