# Performance Budgets

Reference numbers for AAA targets. Adapt to genre, platform, and scope — the point is having numbers and enforcing them.

## Frame budget (60fps = 16.6ms)
- CPU main thread: ~8ms
- CPU render thread: ~4ms
- GPU: ~16ms (can exceed frame time via async if pipelined)
- Budget breakdown: gameplay sim 3ms, rendering submission 3ms, VFX/particles 2ms, audio 1ms, streaming/IO 2ms, headroom 5ms.

## Memory budgets (console, ~16GB usable)
- OS + engine overhead: ~3GB
- Textures: ~4-6GB (streaming, compressed)
- Geometry/meshes: ~2-3GB
- Audio: ~1GB
- Gameplay state/AI: ~1GB
- Headroom: ~2GB
PC min-spec typically 16GB RAM / 6-8GB VRAM.

## Draw calls / triangles
- Console: <10-15k draw calls visible; <5M tris/frame typical for stylized, up to 15M+ for dense realistic scenes with Nanite/Lumen.
- Use instancing for repeated meshes; occlusion culling mandatory for interiors.

## Loading budgets
- Fast travel: <15s (with loading screen tips)
- Level streaming cell: <200ms hitch-free (async)
- Initial boot to menu: <10s console, <15s PC
- Save load: <2s gameplay freeze max; prefer background streaming

## Audio budgets
- Simultaneous voices: 64-128 (console), fewer on mobile
- Streaming music, compressed SFX (Vorbis/ADPCM per platform)
- Voice acting memory: budget 30-60min per language; stream or compress

## VFX budgets per scene
- GPU particles: thousands of particles OK; keep overdraw bounded
- Decals: limited count (deferred decals expensive); use mesh decals where possible
- Transparency: sort carefully; limit stacked transparent surfaces

## Measurement protocol
- Profile on min-spec hardware, not dev machines.
- Capture worst-case: max enemies, max VFX, all systems active.
- Track over time: budget creep is how AAA projects die — enforce weekly.
