# Ultimate Gameplay — AAA Game Production Skill

A master production checklist and quality-gate system for building AAA-caliber games in any engine (Unreal, Unity, Godot, custom). It encodes what separates a finished commercial game from a prototype: not just "do the features" but "do them to shipping standard, in the right order, with evidence."

**53 files** — a complete production bible you can hand to an AI coding agent, a small team, or use yourself.

---

## English

### What it is

**Ultimate Gameplay** is an agent skill and production framework for AAA-quality game development. It turns "make a great game" into an auditable, phase-gated pipeline:

- **24 domain checklists** — every production area from concept vision to release, each with a "How to verify this is AAA" gate.
- **7 phase plans** — preproduction → core foundation → vertical slice → full production → alpha → beta → polish/release, each with entry/exit criteria.
- **10 fill-in templates** — GDD, art bible, tech design, vertical slice plan, QA plan, milestone plan, boss design, quest design, skill tree, UI wireframe spec.
- **10 reference guides** — AAA benchmarks, per-engine notes (Unreal/Unity/Godot), performance budgets, rating board guide, asset naming conventions, anti-patterns, and two UI guides: a **UI slicer guide** (turning mockups into sliced UI assets) and a **UI sprite sheet guide** (building animated sprite-sheet UI).

### The 24 checklist categories

| # | Category | # | Category |
|---|----------|---|----------|
| 01 | Concept & Vision | 13 | Physics & Interaction |
| 02 | Gameplay Mechanics | 14 | Weather & Day/Night |
| 03 | Character Design | 15 | Performance |
| 04 | 3D Modeling & Assets | 16 | Save System |
| 05 | World & Environment | 17 | QA & Testing |
| 06 | Lighting, Rendering & VFX | 18 | Cinematics |
| 07 | Animation | 19 | Accessibility |
| 08 | Enemy AI & Bosses | 20 | Release & Production |
| 09 | Quests & Story | 21 | AAA Detail Differences |
| 10 | RPG Progression | 22 | Quality Gates |
| 11 | UI/UX | 23 | Work Order & Phases |
| 12 | Audio | 24 | Progress Tracker |

### The 7 phases

1. **Phase 1 — Preproduction**: vision, pillars, GDD, art bible, tech design.
2. **Phase 2 — Core Foundation**: engine setup, core loop, save system skeleton, input.
3. **Phase 3 — Vertical Slice**: one complete, polished slice proving the fun.
4. **Phase 4 — Full Production**: all content, systems, and levels at full scope.
5. **Phase 5 — Alpha**: feature-complete, content-incomplete; bugs prioritized.
6. **Phase 6 — Beta**: content-complete; stabilization, performance, balance.
7. **Phase 7 — Polish & Release**: final polish, certification, launch readiness.

### The 10 templates

`gdd-template.md`, `art-bible-template.md`, `tech-design-template.md`, `vertical-slice-plan.md`, `qa-test-plan.md`, `milestone-plan.md`, `boss-design-template.md`, `quest-design-template.md`, `skill-tree-template.md`, `ui-wireframe-spec.md` — each is a fill-in production document you complete per project.

### The 10 reference guides

`aaa-benchmarks.md` (what shipping games actually hit), `engine-notes-unreal.md`, `engine-notes-unity.md`, `engine-notes-godot.md`, `performance-budgets.md` (frame/memory budgets per platform), `rating-board-guide.md` (ESRB/PEGI/IARC), `asset-naming-conventions.md`, `anti-patterns.md` (the failure modes this skill exists to prevent), `ui-slicer-guide.md` (slice a mockup into 9-slice/repeating UI assets), `ui-sprite-sheet-guide.md` (build sprite-sheet UI with states and animation).

### How to use it as an agent skill

1. **Install** — drop this folder into your agent's skills directory (e.g. `~/.omp/agent/managed-skills/ultimate-gameplay/` for omp, or your agent's equivalent skills path).
2. **Audit** — tell the agent "audit my game project against ultimate-gameplay"; it walks the relevant `checklists/*.md` and marks each item done / partial / missing / N-A.
3. **Plan** — ask for a phase plan or milestone ordering; the agent uses `phases/` and `checklists/23-work-order-phases.md` for canonical ordering.
4. **Fill templates** — request the GDD, art bible, boss design, etc.; the agent fills the matching `templates/*.md`.
5. **Verify** — every checklist ends with a "How to verify this is AAA" gate; a phase is not complete until its exit gate passes. `checklists/24-progress-tracker.md` is the living scorecard.

Recommended start: read `SKILL.md` (routing + workflow), then `checklists/21-aaa-detail-differences.md` and `22-quality-gates.md` for the quality bar, then the phase file matching your stage. Read `reference/anti-patterns.md` early.

### File map

```
ultimate-gameplay/
├── SKILL.md                          # Routing doc: when to use, workflow, file map
├── README.md                         # This file (bilingual)
├── checklists/                       # 24 domain audit checklists (01–24)
├── phases/                           # 7 sequential phase plans
├── templates/                        # 10 fill-in production documents
└── reference/                        # 10 reference guides
```

### Workflow (quick version)

1. **Audit** — walk relevant checklists, mark each item.
2. **Gap analysis** — group gaps by phase.
3. **Prioritized fix list** — foundation before content.
4. **Verify** — pass the exit gate before advancing.

---

## Bahasa Indonesia

### Apa ini

**Ultimate Gameplay** adalah skill agen dan framework produksi untuk pengembangan game berkualitas AAA di engine mana pun (Unreal, Unity, Godot, custom). Skill ini mengubah "buat game yang bagus" menjadi pipeline yang bisa diaudit dan berpagar fase: bukan sekadar "kerjakan fiturnya", tetapi "kerjakan sampai standar rilis, dengan urutan yang benar, dan dengan bukti."

**53 file** — buku produksi lengkap yang bisa Anda serahkan ke agen AI coding, tim kecil, atau gunakan sendiri.

### Apa isinya

- **24 checklist domain** — setiap area produksi dari konsep hingga rilis, masing-masing dengan gerbang "bagaimana membuktikan ini AAA".
- **7 rencana fase** — pra-produksi → fondasi inti → vertical slice → produksi penuh → alpha → beta → polish/rilis, masing-masing dengan kriteria masuk/keluar.
- **10 template dokumen** — GDD, art bible, tech design, rencana vertical slice, rencana QA, rencana milestone, desain boss, desain quest, skill tree, spesifikasi wireframe UI.
- **10 panduan referensi** — benchmark AAA, catatan per-engine (Unreal/Unity/Godot), budget performa, panduan rating board, konvensi penamaan aset, anti-pattern, plus dua panduan UI: **panduan UI slicer** (memotong mockup menjadi aset UI 9-slice/berulang) dan **panduan sprite sheet UI** (membangun UI sprite sheet dengan state dan animasi).

### 24 kategori checklist

01 Konsep & Visi · 02 Mekanik Gameplay · 03 Desain Karakter · 04 Modeling 3D & Aset · 05 Dunia & Environment · 06 Lighting, Rendering & VFX · 07 Animasi · 08 AI Musuh & Boss · 09 Quest & Cerita · 10 Progresi RPG · 11 UI/UX · 12 Audio · 13 Fisika & Interaksi · 14 Cuaca & Siang/Malam · 15 Performa · 16 Sistem Save · 17 QA & Testing · 18 Sinematik · 19 Aksesibilitas · 20 Rilis & Produksi · 21 Perbedaan Detail AAA · 22 Quality Gate · 23 Work Order & Fase · 24 Pelacak Progres

### 7 fase

1. **Fase 1 — Pra-produksi**: visi, pilar, GDD, art bible, tech design.
2. **Fase 2 — Fondasi Inti**: setup engine, core loop, kerangka save, input.
3. **Fase 3 — Vertical Slice**: satu slice lengkap dan polished yang membuktikan keseruan.
4. **Fase 4 — Produksi Penuh**: semua konten, sistem, dan level dalam scope penuh.
5. **Fase 5 — Alpha**: fitur lengkap, konten belum lengkap; bug diprioritaskan.
6. **Fase 6 — Beta**: konten lengkap; stabilisasi, performa, balance.
7. **Fase 7 — Polish & Rilis**: polish akhir, sertifikasi, kesiapan launch.

### Cara pakai sebagai skill agen

1. **Instal** — letakkan folder ini ke direktori skill agen Anda (mis. `~/.omp/agent/managed-skills/ultimate-gameplay/` untuk omp, atau path skill setara).
2. **Audit** — minta agen "audit proyek game saya dengan ultimate-gameplay"; ia menelusuri `checklists/*.md` yang relevan dan menandai tiap item selesai / sebagian / belum ada / tidak berlaku.
3. **Rencana** — minta rencana fase atau urutan milestone; agen memakai `phases/` dan `checklists/23-work-order-phases.md` untuk urutan kanonik.
4. **Isi template** — minta GDD, art bible, desain boss, dll.; agen mengisi `templates/*.md` yang sesuai.
5. **Verifikasi** — setiap checklist diakhiri gerbang "bagaimana membuktikan ini AAA"; fase belum selesai sampai exit gate-nya lolos. `checklists/24-progress-tracker.md` adalah scorecard hidup.

Rekomendasi mulai: baca `SKILL.md` (routing + workflow), lalu `checklists/21-aaa-detail-differences.md` dan `22-quality-gates.md` untuk standar kualitas, lalu file fase sesuai tahap Anda. Baca `reference/anti-patterns.md` lebih awal.

### Peta file

Sama seperti struktur di atas — lihat bagian English untuk peta direktori lengkap.

### Workflow (versi cepat)

1. **Audit** — telusuri checklist relevan, tandai tiap item.
2. **Analisis gap** — kelompokkan gap per fase.
3. **Daftar perbaikan prioritas** — fondasi sebelum konten.
4. **Verifikasi** — lolos exit gate sebelum lanjut fase.

---

## License

All Rights Reserved — see [LICENSE](LICENSE). © 2026 VeryCoolApps (PT. Agra Karya Digital).
