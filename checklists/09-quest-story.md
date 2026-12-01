# 09 — Quests & Story

## Quest structure
- [ ] Quest taxonomy: main, side, radiant/world, bounty, secret — each with clear design rules
- [ ] Quest graph documented: dependencies, branching, fail states, and skip logic
- [ ] Every quest has: setup, escalation, climax, resolution — and a reason the player cares
- [ ] Side quests are optional but as polished as main quests (no "fetch quest" filler)
- [ ] Quest markers/minimap guidance helps but doesn't solve the quest for the player

## Narrative
- [ ] Story bible: tone, themes, character voices, lore rules — consistent across all writing
- [ ] Cutscene/dialogue budget per act; voiced vs unvoiced decision documented
- [ ] Player agency: meaningful choices with visible consequences (not all choices converge)
- [ ] Lore delivery layered: environmental storytelling, codex entries, NPC chatter, journals
- [ ] Localization-ready: string tables, text expansion room (German/French +30%), no baked-in text

## Production
- [ ] Dialogue system supports: branching, conditions, barks, subtitles, lip-sync triggers
- [ ] Quest state machine handles save/load mid-quest without corruption
- [ ] All quests playtested for soft-locks: can the player complete this if they do X weird thing?

## How to verify this is AAA
Every quest could be a standalone short story; choices matter; a player finishing only main quests still gets a complete narrative arc.
