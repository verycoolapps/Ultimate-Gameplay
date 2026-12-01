# 06 — Lighting, Rendering & VFX

## Lighting art direction
- [ ] Lighting bible exists: key/fill/rim ratios, color temperature per biome/time
- [ ] Every area has a deliberate lighting mood tied to narrative beat
- [ ] Practical lights placed with physical motivation (windows, fires, screens)
- [ ] Exposure and tone mapping tuned per scene; HDR bloom thresholds controlled, not global-only

## Rendering features per engine
- [ ] Engine GI solution chosen and tuned (UE5 Lumen, Unity HDRP/URP GI, Godot SDFGI/VoxelGI)
- [ ] Reflection quality: SSR + probe/reflection captures; no black or stale reflections at hero moments
- [ ] Shadow settings: cascade splits tuned, contact shadows where needed, no shadow acne on hero assets
- [ ] Global shader quality consistent: skin, hair, eyes, cloth get dedicated shading models

## VFX
- [ ] VFX style guide: particle budget per effect type, color language, lifetime rules
- [ ] Impact VFX tiered: light/medium/heavy hits get proportionally different feedback
- [ ] Environmental VFX (dust, leaves, rain, sparks) have emission sources placed in world, not screen-space only
- [ ] Niagara/Unity VFX Graph/Godot particles used for GPU-scale effects; CPU particles reserved for interactive/simple FX

## Performance
- [ ] Overdraw audited (GPU profiler); transparent surfaces minimized and sorted
- [ ] VFX budgets per scene documented and enforced in QA

## How to verify this is AAA
Hero scenes match the art bible's lighting signature exactly, GI has no visible leaking/flickering, and VFX feel physical — dust kicks up on landing, sparks scatter on metal.
