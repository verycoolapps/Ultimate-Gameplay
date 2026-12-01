# 16 — Save System & Persistence

## Save architecture
- [ ] Save system design doc: what saves, when, where (local/cloud/cross-platform)
- [ ] Save slots: multiple slots supported; autosave slots separate from manual
- [ ] Save versioning: schema version tracked; migration path for updates documented
- [ ] Save corruption handling: backup saves, corruption detection, recovery path

## Save coverage
- [ ] Player state saved: position, health, resources, inventory, equipment, skills, quests, world state
- [ ] World state saved: NPC positions, chest contents, door states, destructible damage, picked-up items
- [ ] Settings saved: all options persist across sessions
- [ ] Progression saved: unlocks, achievements, collectibles, best times

## Technical
- [ ] Save/load performance: <2 seconds for full save load; no hitches during gameplay autosave
- [ ] Cloud save integration: conflict resolution (last-write-wins or merge strategy documented)
- [ ] Save during combat/cutscene handled gracefully (deferred save or checkpoint system)
- [ ] Cross-platform save compatibility (if applicable): format portable, platform-specific data isolated

## How to verify this is AAA
Player can quit anywhere and resume exactly; no save corruption after crash; cloud saves sync reliably; save migration works across game updates.
