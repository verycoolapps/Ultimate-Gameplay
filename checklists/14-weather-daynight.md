# 14 — Weather & Day/Night Cycle

## Day/night cycle
- [ ] Cycle duration configurable (real-time or accelerated); sky, sun, moon, stars all move coherently
- [ ] Lighting transitions between time-of-day states are smooth (no popping)
- [ ] NPC schedules react to time (shops open/close, guards change posts, lighting changes)
- [ ] Quest timing: time-sensitive quests have clear indicators; no soft-locks from sleeping through deadline

## Weather system
- [ ] Weather states: clear, overcast, rain, snow, fog, storm — each with distinct visuals + audio + gameplay effects
- [ ] Weather transitions gradual (clouds gather, wind picks up) — no instant state flips
- [ ] Weather affects gameplay where appropriate: rain reduces visibility, snow slows movement, storm disables air assets
- [ ] Weather variety across biomes: desert dust, forest mist, mountain snow — not one global system

## Technical
- [ ] Weather system performance: particle counts budgeted, GPU particles preferred
- [ ] Weather save/load: current weather state persists correctly
- [ ] Weather affects lighting: cloud cover dims sun, rain creates wet-surface reflections

## How to verify this is AAA
A player can tell time of day by light alone; weather changes feel atmospheric not annoying; gameplay systems (NPCs, quests, combat) react believably.
