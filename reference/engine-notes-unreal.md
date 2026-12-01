# Unreal Engine 5 Notes — AAA Checklist Mapping

## Rendering
- Lumen GI: enable for Nanite-heavy scenes; tune Final Gather quality per platform; Lumen works best with emissive surfaces kept modest.
- Nanite: use for hero environment meshes; keep foliage/skinning on traditional path; watch triangle-density budgets on min-spec.
- Virtual Shadow Maps: tune cache invalidation; use shadow bias fixes on thin geometry (fences, leaves).
- Path Tracer: offline/preview only — never target for shipping.
- Niagara: default VFX choice; use GPU sims for crowds/weather; CPU sims only for gameplay-critical interactive FX.

## World & streaming
- World Partition: size cells to console memory; use Data Layers for interior/exterior streaming; HLOD for distant landscape.
- Landscape: sculpt + paint at playable scale; use Runtime Virtual Texturing for terrain-material blends.
- PCG (Procedural Content Generation): scatter foliage/rocks via graph; keep seeds deterministic for multiplayer.

## Animation & characters
- Control Rig + IK Retargeter: standard pipeline for shared skeletons across character variants.
- Motion Matching (5.4+): evaluate vs. traditional state machines for locomotion; costs memory for pose database.
- MetaHumans: fastest path to cinematic-quality faces; customize or accept library look.
- Groom for hair/fur; Groom binding for cloth/hair simulation on heroes.

## Gameplay systems
- GAS (Gameplay Ability System): use for ability/status effects if scope justifies; overkill for simple games.
- Enhanced Input: remapping, chord support, platform input abstractions.
- Common UI / MVVM: for complex menus; UMG alone gets messy at RPG inventory scale.
- SaveGame system: serialize to custom save format; use async saving to avoid hitches.

## Performance
- Profile with Unreal Insights + RenderDoc; stat commands (stat unit, stat gpu).
- Shader permutation control: limit material features on min-spec; use shader complexity view.
- Mass Entity / MassAI: for crowd-scale NPCs (hundreds+).
- Niagara signficance/ culling: auto-cull offscreen emitters.
