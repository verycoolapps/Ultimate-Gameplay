# 03 — Character Design (Heroes, NPCs, Enemies)

## Silhouette & identity
- [ ] Every major character has a distinct silhouette readable at 20m in gameplay camera
- [ ] Color script per character: value structure, palette separation from environment
- [ ] Facial design survives close-up cinematics AND low-poly gameplay LODs
- [ ] Each character has a mechanical identity (role) AND a narrative identity — both documented

## Model/rig standards
- [ ] Polygon budgets per platform tier documented (hero ~30-80k tris AAA, NPC 15-40k, enemy 5-20k)
- [ ] Edge-flow clean topology; no n-gons on deforming surfaces; quads preferred
- [ ] Rig: clean bone naming convention, IK/FK setup documented, facial bones or blendshapes present
- [ ] Skin weights normalized, max 4 influences (8 only where cert allows), no candy-wrapper artifacts
- [ ] LOD chain defined: LOD0-LOD3+ with screen-size thresholds; LODs preserve silhouette

## Animation readiness
- [ ] Character designed knowing its animation set (walk/run/idle/combat/interaction list exists)
- [ ] Attachment points/socket names standardized (weapon_r, hand_l, head, spine_03)
- [ ] Cloth/hair bones or physics rig planned if the character has garments or long hair

## Naming & organization
- [ ] Asset naming follows reference/asset-naming-conventions.md
- [ ] Source files (.blend/.ma/.max), exports, textures in agreed folder structure

## How to verify this is AAA
Characters are identifiable by silhouette alone in a lineup render, rigs animate cleanly with zero weight artifacts, and LOD chains hold up at gameplay distances on target hardware.
