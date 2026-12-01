# 15 — Performance & Optimization

## Budgets
- [ ] Frame rate target documented per platform (60fps console/PC, 30fps min-spec, 120fps competitive)
- [ ] Memory budget per platform documented and tracked (RAM, VRAM, storage)
- [ ] Draw call budget, triangle budget, texture memory budget per scene documented
- [ ] Loading time targets: fast travel <15s, level load <30s, initial boot <10s to menu

## Profiling & optimization
- [ ] CPU profiler used: script bottlenecks, GC spikes, draw call overhead identified and fixed
- [ ] GPU profiler used: overdraw, fill rate, shader complexity, texture bandwidth audited
- [ ] Memory profiler: texture streaming, object pooling, leak detection (no growing memory over session)
- [ ] Streaming: world cells load/unload without hitches; async loading used throughout

## Platform-specific
- [ ] Min-spec hardware identified and tested; game runs at target fps on lowest supported spec
- [ ] Console certification requirements understood and met (memory, save, suspend/resume, rating)
- [ ] PC: scalable graphics presets (Low/Medium/High/Ultra) with documented trade-offs

## Sustained performance
- [ ] 1-hour soak test: no memory leaks, no thermal throttling, stable fps
- [ ] Worst-case scenarios profiled: max enemy count, max VFX, max draw calls
- [ ] Frame pacing consistent (no spikes); GPU/CPU bound identified and addressed

## How to verify this is AAA
Game holds target fps on min-spec during worst-case scenarios; loading is fast; no crashes after extended play; memory usage stable.
