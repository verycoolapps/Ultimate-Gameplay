# 05 — World & Environment Design

## Layout & flow
- [ ] World map serves the gameplay loop: every area has a reason to exist
- [ ] Critical path readable without a map marker overload (landmark silhouettes, light towers)
- [ ] Player traversal matches level geometry (no invisible walls unless intentional and fair)
- [ ] Backtracking is minimized or rewarded; shortcuts exist for power players
- [ ] Loading boundaries placed where players naturally pause (doorways, elevators, transitions)

## Biomes & variety
- [ ] Each biome has distinct silhouette language, palette, audio palette, and lighting signature
- [ ] Transition zones between biomes are designed, not abrupt pop-in
- [ ] Density targets per area defined (object count, foliage, clutter) and budgeted

## Landmarks & navigation
- [ ] 3-5 hero landmarks per major region, visible from multiple approach vectors
- [ ] Wayfinding works without UI: light direction, color coding, architecture language
- [ ] Minimap/fast travel gated behind discovered locations (never free unlock of unexplored content)

## Technical world
- [ ] World partition / streaming cells sized to memory and load-time budgets
- [ ] HLOD or imposter system for distant geometry (UE5 HLOD, Unity LOD groups, Godot visibility ranges)
- [ ] Terrain tool chosen and documented (UE5 Landscape, Unity Terrain, Godot Terrain3D or custom)

## How to verify this is AAA
A player can navigate the world for 30 minutes using only landmark recognition, every biome is visually distinct at a glance, and streaming produces zero visible pop-in on min-spec hardware.
