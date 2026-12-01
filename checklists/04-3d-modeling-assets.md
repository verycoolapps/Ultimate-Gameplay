# 04 — 3D Modeling & Asset Pipeline

## Environment assets
- [ ] Modular kit approach: walls, floors, trims, pillars built to a documented grid size
- [ ] Kit pieces snap together with zero gaps/overlaps; trim pieces cover seams
- [ ] Texel density consistent across all assets (documented px/meter target)
- [ ] Trim sheets and decals used for edge wear instead of unique geometry

## Props & set dressing
- [ ] Hero props get unique modeling + texturing; background props use kitbash/instancing
- [ ] Interactive props have collision + interaction logic defined before art is final
- [ ] Every visible surface answers "why is this here" — set dressing serves navigation or story

## Texture pipeline
- [ ] Texture resolution plan: hero 2-4k, environment 1-2k, UI 1-2k, per platform memory budget
- [ ] Texture compression format chosen per platform (BC7/ASTC/ETC2); no uncompressed textures in shipping build
- [ ] Normal/AO/ORM packing standardized; roughness in correct channel
- [ ] Texture streaming / virtual texturing enabled for open-world-scale projects

## Import/export discipline
- [ ] Scale verified on import (1 unit = 1 meter or engine convention, documented)
- [ ] Pivot/origin points consistent and documented per asset class
- [ ] Collision meshes separate from render meshes; simple primitives for complex shapes
- [ ] Automated import pipeline or import checklist prevents manual error

## How to verify this is AAA
A scene built entirely from kit pieces shows no visible seams, texel density is uniform, and total texture memory fits the platform budget with headroom for streaming.
