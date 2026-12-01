# Unity Notes — AAA Checklist Mapping

## Rendering
- URP: mobile/PC mid-range; enable SSAO, HDR, decals within budget. HDRP: console/PC flagship only — heavy on memory and requires RTX-class for full features.
- GPU Resident Drawer + BatchRendererGroup: required for URP draw-call scaling; SRP Batcher alone insufficient at AAA density.
- Shader Graph: team standard for surface shaders; hand-write HLSL only for hero/custom effects.
- Addressables: mandatory for asset streaming on large worlds; avoid Resources folder entirely.

## World & streaming
- Terrain: Unity Terrain + Tree/Detail prototypes; or custom chunked mesh terrain for stylized games.
- Occlusion culling: bake per-scene; pair with LOD groups (LODGroup component) aggressively.
- Streaming: implement additive scene loading or use existing solutions; AsyncOperation with progress for loading screens.

## Animation & characters
- Mecanim/Animation Rigging package: IK and constraints for procedural polish.
- Timeline + Cinemachine: cutscene and camera direction standard.
- Retargeting: use Humanoid rig for shared animations across characters (watch muscle/clavicle artifacts).

## Gameplay systems
- ScriptableObjects for data-driven design: items, abilities, encounters as assets, not code.
- ECS/DOTS: only for crowd-scale simulations (thousands of entities); complexity high — adopt late or never.
- Netcode for GameObjects / Netcode for Entities: choose early; migrating mid-project is painful.
- Input System package: required for remapping/gamepad parity.

## Performance
- Profile with Profiler + Frame Debugger + RenderDoc; memory via Memory Profiler package.
- GPU instancing: verify enabled on repeated props; SRP Batcher compatibility for custom shaders.
- Texture streaming: enable for large worlds; ASTC/BC7 compression per platform.
- Burst + Jobs for hot paths; avoid managed allocations in Update loops.
