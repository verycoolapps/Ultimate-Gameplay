# 18 — Cinematics & Cutscenes

## In-engine cinematics
- [ ] Camera system: multiple camera types (static, tracking, orbit, first-person) implemented
- [ ] Camera cuts timed to dialogue beats and action; never disorienting
- [ ] Letterbox bars, depth of field, motion blur controlled per cinematic type
- [ ] Skip option available for all skippable cinematics; hold-to-skip vs toggle decided

## Pre-rendered cinematics (if used)
- [ ] Pre-render pipeline: resolution, codec, compression, memory budget documented
- [ ] Pre-render quality matches in-engine visual standard (no jarring style shift)
- [ ] Pre-render file size optimized: streaming, not all loaded at once
- [ ] Pre-render skippable if gameplay is time-sensitive

## Direction & storytelling
- [ ] Cinematic script: shot list, camera angles, lens choices, pacing documented
- [ ] Character performance captured or hand-keyed; facial animation present
- [ ] Music and SFX synced to cinematic beats; stingers on key moments
- [ ] Cinematics serve story, not just exposition — every cutscene earns its length

## Technical
- [ ] Cinematic triggers: start/end conditions, interruption handling (player death, quit)
- [ ] Performance: cinematic scenes profiled; LOD/VFX budgets respected
- [ ] Localization: subtitles for all dialogue; text expansion handled

## How to verify this is AAA
Cinematics feel like a AAA film: deliberate pacing, perfect sync, skippable but never annoying; no camera sickness or disorientation.
