# Anti-Patterns — How AAA Projects Fail

## Production anti-patterns
- **Scope creep by feature accretion**: every team adds "one more system" until nothing is polished. Counter: pillars + cut list signed weekly.
- **Polish deferred to "the end"**: there is no end; polish is continuous or never. Counter: every phase has a polish pass; vertical slice sets the bar.
- **Prototype gravity**: prototype code becomes production code with duct tape. Counter: throwaway prototypes are sacred — plan the rewrite.
- **Hero asset trap**: one gorgeous area masks mediocrity elsewhere. Counter: quality gate measures the worst area, not the best.
- **Schedule fiction**: dates committed without buffer. Counter: add 20-30% contingency; report slip early.

## Technical anti-patterns
- **Premature optimization**: optimizing before profiling. Counter: measure first, optimize the measured bottleneck.
- **Big-bang integration**: everything integrated at once at the end. Counter: continuous integration from week 1; vertical slice forces early integration.
- **Save system bolted on late**: save/load retrofitted causes data corruption nightmares. Counter: save architecture in core foundation phase.
- **Localization afterthought**: text baked into textures/UI. Counter: string tables and layout expansion from day one.
- **Performance budget ignored until beta**: impossible to fix in beta. Counter: budgets enforced from preproduction; weekly perf reviews.

## Design anti-patterns
- **Mechanics without feel**: systems that work but feel wrong (floaty jumps, weak hits). Counter: game-feel pass — hitstop, screenshake, sound layering, animation cancel.
- **UI that fights the player**: cluttered HUD, hidden objectives. Counter: diegetic-first design; show only what's needed now.
- **AI that waits its turn**: enemies standing in queue to attack. Counter: token/spacing system + flank behavior + telegraphs.
- **Content treadmill**: more quests/levels instead of better ones. Counter: cut list; depth over breadth.
- **Accessibility as DLC**: remapping/colorblind as patches. Counter: accessibility in engine architecture from foundation phase.

## Team anti-patterns
- **Crunculture by default**: sustained overtime as plan, not exception. Counter: sustainable pace; crunch only for known ship crunch.
- **Documentation rot**: wiki written once, never updated. Counter: living docs; decision logs updated per milestone.
- **Bus factor of one**: only one person knows the save system. Counter: pairing + docs + cross-training on critical systems.
