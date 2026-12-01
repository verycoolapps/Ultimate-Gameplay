# 02 — Gameplay Mechanics (Core Loop)

## Core loop
- [ ] Core loop (30-second, 5-minute, session) documented and prototyped
- [ ] Core loop is fun with placeholder art — fun is proven before production cost is sunk
- [ ] Every mechanic answers "what does the player DO" — verbs, not nouns
- [ ] Secondary systems all feed back into the core loop (no orphaned features)

## Controls & input
- [ ] Input spec per platform: keyboard/mouse, gamepad (full remapping), touch if applicable
- [ ] Dead zones, stick curves, and aim assist tuned per platform certification requirements
- [ ] Input buffering and coyote-time-style forgiveness on critical actions (jump, dodge, parry)
- [ ] Settings menu exposes every input-related option players expect (invert Y, sensitivity, vibration)

## Combat/mechanic depth (if applicable)
- [ ] Attack variety: melee, ranged, abilities — each mechanically distinct, not reskins
- [ ] Combo/cancel system with deliberate animation cancel windows documented
- [ ] Hit feedback hierarchy: hitstop, camera shake, knockback, sound, VFX all tiered by hit weight
- [ ] Enemy telegraphs readable at gameplay camera distance (silhouette + audio cue + animation)
- [ ] Difficulty settings adjust real parameters (damage, aggression, timing), not just numbers

## Iteration evidence
- [ ] Playtest notes logged per build; mechanics tuned from observed player behavior, not guesses
- [ ] Metrics instrumentation planned (session length, death locations, ability usage)

## How to verify this is AAA
A new player can learn the core loop in <10 minutes without a tutorial wall, and a skilled player has depth worth 100+ hours. Controls feel identical across input devices and pass platform cert requirements.
