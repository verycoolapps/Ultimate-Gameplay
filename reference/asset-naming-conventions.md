# Asset Naming Conventions

Pick one convention, document it, enforce it in review. Consistency is what makes a 500-person team efficient.

## Recommended pattern (Unreal-style, adaptable)
`[Category]_[Name]_[Descriptor]_[Variant]_[Suffix]`

## Categories (prefix)
- `SM_` static mesh, `SK_` skeletal mesh, `TX_` texture, `T_` material
- `A_` animation, `SFX_` sound effect, `MUS_` music, `VO_` voice line
- `W_` weapon, `CHAR_` character, `NPC_` npc, `PROP_` prop, `ENV_` environment piece
- `UI_` interface asset, `VFX_` effect, `CS_` cinematic/cutscene
- `LVL_` level/scene, `BLU_` blueprint/logic, `DA_` data asset, `DT_` data table

## Suffixes
- `_LOD0..LOD4`, `_HLOD`, `_Collision` (collision mesh), `_Phys` (physics asset)
- `_D` diffuse/albedo, `_N` normal, `_ORM` occlusion-roughness-metallic, `_E` emissive, `_MRA` metal-rough-ao
- `_BC` / `_PC` / `_PS5` platform variants; `_NSFW` never ship, use proper naming only

## Rules
- Lowercase or PascalCase per engine convention — never mixed.
- No spaces, no special characters, no leading numbers.
- Version suffixes only on WIP files (`_v02`), never on shipped assets.
- Texture suffix describes content, not usage slot (`_D` not `_Color`).
- Prefix denotes asset TYPE so pipelines can auto-route (`SM_` → static mesh importer).

## Folder structure (parallel convention)
```
/GameName
  /Art
    /Characters/HeroName/{Meshes,Textures,Rigs,Anims}
    /Environments/{Biome}/{Meshes,Textures,Materials}
    /Props/{Category}/{Meshes,Textures}
    /VFX/{Meshes,Textures}
    /UI/{Textures,Fonts,Atlases}
  /Audio/{Music,SFX,VO,Ambience}
  /Design/{Data,Quests,Items}
  /Code/{Source}
  /Levels/{World}/{Sublevel}
```

## Migration
- Run a one-time rename script against the convention; enforce via pre-commit/pre-submit checks or DCC plugins.
- Broken references after rename are the #1 risk — use engine-aware rename tools, not raw filesystem renames.
