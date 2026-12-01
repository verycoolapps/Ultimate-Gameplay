# UI Slicer Guide — 9-Slice / 9-Patch Scaling

How to build UI frames that scale to any resolution without distortion. Core technique behind every AAA menu.

## The problem
A button sprite stretched from 256x64 to 512x128 looks broken: corners distort, borders smear, the center texture stretches unevenly. 9-slicing fixes this by dividing the image into a 3x3 grid and stretching only the center and edges, never the corners.

## The math
Image divided into 9 regions by 4 slice lines: two vertical (left border, right border) and two horizontal (top border, bottom border). Corner regions scale 1:1 (never stretch); edge regions stretch in ONE axis only; center stretches in both.

```
+----+----+----+
| TL |  T | TR |   T = top edge (stretches X only)
+----+----+----+
| L  |  C |  R  |   L/R = side edges (stretch Y only)
+----+----+----+
| BL |  B | BR |   C = center (stretches both)
+----+----+----+
```

Border widths are measured in source pixels: `borderLeft`, `borderRight`, `borderTop`, `borderBottom` (CSS: `border-image-slice` / `border-width` + `border-image`).

## Border detection (finding slice lines)
1. Visual: corners must contain the frame's decorative detail (rounded corners, rivets, bevels). Slice lines go just INSIDE the flat border area.
2. Pixel scan: walk inward from each edge until pixels stop being "border-like" (uniform color/alpha, no gradient detail).
3. Rule of thumb: border = the minimum width where stretching is invisible. Too small → corners distort; too large → wasted texture space and visible seams.
4. Keep borders symmetric where the art is symmetric; asymmetric borders are legal but document why.

## Slice presets (starting values, tune per art)
| Element | Typical border (px on 256px source) | Notes |
|---|---|---|
| Button | 24-32px all sides | Corners carry the bevel/rounding |
| Panel/window | 32-48px | Larger ornaments → larger borders |
| Dialog box | 40-64px | Ornate frames need generous corners |
| Input field | 16-24px | Slim frames, small corners |
| Health bar frame | 8-16px | Minimal chrome |
| Tooltip | 16-24px | Small element, small borders |

## Engine implementations

### Unity uGUI (Image + Sprite)
- Sprite Editor → Border field (L/B/R/T in pixels) → apply.
- `Image.type = Sliced`; `pixelsPerUnitMultiplier` controls how border scales with canvas.
- Canvas Scaler: use Scale With Screen Size (reference 1920x1080) so slices stay crisp.
- Tiled vs Sliced: Tiled repeats the center (good for patterns); Sliced stretches it (good for gradients).

### Unreal UMG / Slate
- UMG `Image` with brush `Draw As = Border`; set `Margin` (left/top/right/bottom in brush space) + `Image Size`/`Draw Size`.
- Slate `SBorder`/`FSlateBrush` with `Margin` + `ImageSize`; UMG is the practical path for game UI.
- DPI scale: UMG scales via `DPIScaleRule`; verify borders at 100%/150%/200% UI scale.

### Godot 4 NinePatchRect
- `NinePatchRect` node: set `patch_margin_left/top/right/bottom` (pixels) and texture.
- `axis_stretch` property: controls whether left/right/top/bottom stretch independently — set to `Both` for frames, or per-axis for bars.
- For tiling patterns use `TextureRect` with `stretch_mode = Tile` instead.

### CSS/web (for reference)
- `border-image: url(frame.png) 32 fill / 32px stretch;` — slice 32px, allow center fill.
- `border-image-slice` accepts 1-4 values (top right bottom left shorthand like `border-width`).

## Runtime scaling rules
- Author UI art at 2x-4x the logical size, or author at 1x and rely on mipmaps — decide per project and document.
- Prefer vector/SDF text for all dynamic strings; never bake text into sliced frames.
- At extreme aspect ratios (ultrawide, portrait), constrain panels to max-width and let center stretch — never let borders approach each other (min element size = left+right+2*corner, top+bottom+2*corner).
- Test at minimum supported resolution AND maximum UI scale setting.

## Decision table: slice vs scale vs redraw
| Situation | Approach |
|---|---|
| Frame with ornamented corners, variable size | **9-slice** |
| Solid/gradient fill, any size | **9-slice** or plain color/9-slice with tiny borders |
| Repeating pattern (grille, carbon fiber) | **Tile** (Tiled mode / TextureRect Tile) — never stretch |
| Photographic/unique art per screen | **Redraw per size** or fixed-size layout |
| Icon inside frame | Separate sprite, not part of sliced texture |
| Thin divider/line | 1px-3px sliced or plain color rect — don't slice a 4px image |
| Circular/organic frame | Slicing fails — use mesh/SDF or fixed aspect |

## Common failures
- Borders too thin → corners visibly pinch at large sizes.
- Center contains important detail → it stretches ugly; keep center low-detail (gradient/flat).
- Non-integer scaling → blurry borders; snap UI scale or use integer-friendly sizes.
- NinePatch on already-compressed atlas with bleeding → dark/light fringe lines; pad atlas cells (see ui-sprite-sheet-guide.md).
