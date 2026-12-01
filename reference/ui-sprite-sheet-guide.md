# UI Sprite Sheet Guide

Packing UI art into atlases/sprite sheets for performance and crispness.

## Why atlases
- One draw call per atlas instead of one per sprite (critical for UI-heavy games).
- Predictable memory: one texture, known size.
- Enables trim/pack algorithms that reclaim empty space.

## Packing formats
- **Atlas texture + JSON/XML/atlas data**: engine reads frame rects at runtime.
  - JSON (TexturePacker JSON-Hash/Array), XML (Starling/LibGDX style), `.atlas` (Godot), `.tps`/`.pack` (proprietary).
- **Engine-native**: Unity Sprite Atlas, Unreal Paper2D atlas, Godot AtlasTexture — prefer native when tooling exists.

## Packing algorithm essentials
- **Shelf/MaxRects**: pack rectangles into fixed atlas; MaxRects gives best density (~90%+).
- **Power-of-two atlases**: 1024/2048/4096; mobile cap at 2048 or 1024.
- **Padding**: 2-4px between sprites minimum; 8px if mipmaps enabled or filtering bleeds (bilinear pulls neighbor pixels). For UI atlases rendered at native res without mipmaps, 2px often suffices — verify edges.
- **Extrude/bleed edge pixels**: duplicate border pixels outward to prevent dark fringes when filtering samples outside the frame.

## Trimming vs padding
- **Trim**: remove fully transparent border pixels; store offset (`spriteSourceSize`/`sourceSize` in JSON) so runtime can restore original placement.
- **When to trim**: irregular sprites (icons, emblems). Always keep pivot math consistent.
- **When NOT to trim**: 9-slice frames (borders must stay intact), tiled patterns, sprites where transparent margin is semantic.
- **Pivot/anchor**: store per-sprite pivot (e.g., center, top-left) in the atlas data; UI layouts depend on consistent anchors — document convention (center-anchor for icons, top-left for panels).

## Multi-resolution (@2x/@3x)
- Author UI art at base logical resolution (e.g., 1080p reference = 1x).
- Export @2x and @3x variants OR rely on engine scaling + mipmaps.
- AAA approach: vector/SDF for text and simple shapes; raster atlases per resolution bucket for ornate art.
- Naming: `ui_icons_atlas_1x.png`, `_2x`, `_3x` — runtime picks by DPI scale setting.
- Never ship a single 4K atlas scaled down for all resolutions — wasteful and blurry at 1x.

## Tool recommendations
- **TexturePacker** (paid, industry standard): best packing, all formats, CLI for CI.
- **Free alternatives**: shoebox, Free Texture Packer, libgdx texture packer, ImageMagick+custom script for simple cases.
- **Engine-native**: Unity Sprite Atlas (built-in), Godot AtlasTexture + editor import, Unreal Paper2D/Atlas.
- **Pipeline rule**: atlases rebuilt by build script, never hand-edited; sprite additions trigger repack automatically.

## Runtime atlas loading
- Load atlas texture + data file together; parse frame rects once at startup.
- Reference sprites by name/key, not coordinates — repacks must not break code.
- Unload atlases for unused UI screens on memory-constrained platforms.
- Premultiply alpha consistently; wrong alpha mode = dark/halo fringes on edges.

## AAA-quality checklist for UI art
- [ ] All UI sprites sourced at consistent resolution and style (no mixed artists' looks).
- [ ] 9-slice applied to every resizable frame; verified at min and max sizes.
- [ ] Text is live font rendering, never baked into atlases (localization + accessibility).
- [ ] Icons have consistent padding, optical size, and visual weight across the set.
- [ ] Focus/hover/pressed/disabled states exist for every interactive element.
- [ ] Atlases packed at >85% density; power-of-two; compression format per platform.
- [ ] No visible bleeding, fringes, or shimmer at supported resolutions and UI scales.
- [ ] Colorblind-safe: information not conveyed by color alone.
- [ ] All art reviewed at actual gameplay camera/UI scale, not 400% zoom.
