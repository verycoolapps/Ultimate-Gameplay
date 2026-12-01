# 12 — Audio & Sound Design

## Music
- [ ] Music direction doc: style, leitmotifs per character/faction, dynamic layers defined
- [ ] Adaptive music system: combat/exploration/boss layers crossfade on gameplay state
- [ ] Stingers for: player death, boss phase change, quest complete, discovery, level up
- [ ] Music transitions smooth (no hard cuts); loop points inaudible

## SFX & ambience
- [ ] Sound effect vocabulary documented: material-based impact sounds (metal, wood, flesh, stone)
- [ ] Every interactive object has a sound; footsteps vary by surface material
- [ ] Ambience beds per biome + time of day; ambient audio never silent
- [ ] 3D spatialization: sounds positioned correctly, occlusion for indoor/outdoor

## Voice & dialogue
- [ ] Dialogue recorded with consistent direction; lip-sync or subtitles for all voiced lines
- [ ] NPC barks for ambient life: greeting, combat, idle chatter — not repetitive loops
- [ ] Subtitle system: speaker name, text size options, background readability

## Technical
- [ ] Audio middleware chosen (Wwise, FMOD, or engine-native) and implemented
- [ ] Audio budgets: voice count limits, SFX polyphony caps, memory footprint documented
- [ ] Mixing: loudness normalized (target -16 to -14 LUFS integrated), no clipping
- [ ] Audio settings: master/music/SFX/voice sliders, mute options per category

## How to verify this is AAA
Blind test: players can identify location by ambience alone; music shifts feel earned; no audio clipping or missing sounds in any tested scenario.
