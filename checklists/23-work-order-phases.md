# 23 — Work Order & Phase Sequencing

## Canonical build order
AAA games are built in layers. Each layer depends on the previous. Skipping layers creates rework.

### Layer 1: Foundation (Preproduction -> Core Foundation)
1. Design pillars, scope, GDD, art bible, tech design
2. Core loop prototype (greybox, placeholder art)
3. Player controller, camera, basic combat/movement
4. Save system architecture, input system, settings framework
5. Performance budgets documented and enforced from day one

### Layer 2: Vertical Slice (Core Foundation -> Vertical Slice)
6. One complete area at target quality (art, lighting, audio, animation)
7. All core systems integrated: combat, AI, quests, UI, progression
8. One boss or major encounter at full quality
9. Performance profiling and optimization pass
10. Playtest and iterate on fun, difficulty, pacing

### Layer 3: Full Production (Vertical Slice -> Full Production)
11. Content production: all levels, enemies, quests, cinematics, dialogue
12. System completion: all features, all UI screens, all menus
13. Audio production: music, SFX, voice, ambience
14. Bug fixing and polish pass
15. Performance optimization for all content

### Layer 4: Alpha -> Beta -> Release
16. Alpha: feature-complete, all content in, major bugs fixed
17. Beta: content-complete, bug-free, performance locked, certification
18. Polish: final QA, accessibility audit, localization verification
19. Release: launch, monitor, hotfix, post-launch support

## Dependency rules
- Art can't be final before mechanics are locked (animation depends on mechanics)
- Audio can't be final before gameplay timing is locked (SFX sync to animation)
- Quests can't be written before world layout is final (quest flow depends on space)
- UI can't be final before all screens are defined (menus depend on features)
- Performance can't be optimized before content is in (budgets change with content)

## How to verify this is AAA
No rework due to wrong order; each phase built on solid foundation; no "we had to redo X because Y wasn't ready."
