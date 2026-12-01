# Godot 4 Notes — AAA Checklist Mapping

## Rendering
- Forward+ renderer: default for desktop AAA look — clustered lighting, SDFGI, volumetric fog. Mobile renderer for low-end/mobile targets.
- SDFGI: real-time GI for dynamic scenes; tune cascade resolution and probe updates. VoxelGI: baked alternative for static scenes.
- Physical sky + volumetric fog + SSAO/SSIL: combine for cinematic depth; watch fill-rate cost on integrated GPUs.
- Particles: GPUParticles3D for scale; process materials for custom behavior; ParticleProcessMaterial nodes for editor control.

## World & streaming
- GridMap: fast block-based levels; WorldEnvironment + WorldBoundary for open areas.
- Chunked loading: implement via visible-on-screen loaders or addons; Godot has no built-in world partition — design your own cell system early.
- Terrain3D plugin: de facto standard for heightmap terrain (not core yet).
- LOD: mesh LODs via meshoptimizer or manual; visibility ranges on nodes for distance culling.

## Animation & characters
- AnimationTree: state machines and blend spaces; use for locomotion. AnimationPlayer for simple clips.
- SkeletonIK3D + PhysicalBoneSimulator3D: ragdoll, FABRIK IK, procedural secondary motion.
- GLTF/glb pipeline: Blender export standard; ensure skinning/animations verified on import.

## Gameplay systems
- Autoloads for global state; @export/@export_group for data-driven resources (.tres).
- Signals everywhere: decouple systems via signals instead of direct calls.
- GDScript for gameplay, C# if team prefers — pick one, don't mix per-system.
- ResourceSaver/custom resources for save system; JSON or binary serialization.

## Performance
- Profile with built-in profiler + monitors; use RenderingServer/PhysicsServer direct calls in hot paths.
- MultiMeshInstance3D for crowds/vegetation instancing.
- GDScript is slow in tight loops — move hot code to C# or use servers/threads.
- Export templates per platform; test on real hardware early (mobile especially).
