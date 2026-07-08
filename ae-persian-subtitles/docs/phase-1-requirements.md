# Phase 1 — Requirements Analysis

**Project:** Offline Persian Auto-Subtitle Extension for Adobe After Effects
**Status:** Draft for approval — no architecture or code has been written yet.

This document exists to pin down scope, constraints, and open decisions *before*
any design or implementation work starts, per the phased process requested.
Phase 2 (architecture) will build directly on whatever is agreed here.

---

## 1. Product Summary

A commercial-grade After Effects panel that takes audio/video from a project
(or an imported file), transcribes Persian speech entirely offline using
Faster-Whisper, cleans and segments the result with a dedicated Persian NLP
pipeline, and produces styled, animated, timeline-synced subtitles that the
editor can fine-tune in a built-in editor and export to standard subtitle
formats. No network access is required at runtime.

## 2. Functional Scope (from the brief, grouped)

| Area | Core capabilities |
|---|---|
| Speech recognition | Faster-Whisper (large-v3), CUDA + CPU fallback, hardware auto-detect, word/sentence timestamps, pause/resume/cancel, queue |
| Persian NLP | Script normalization (Yeh/Kaf), spacing/half-space fixes, punctuation insertion, entity preservation (names, dates, numbers, compounds), digit style toggle |
| Subtitle segmentation | Meaning/grammar/rhythm-aware splitting, CPS/WPM-driven timing, protected units (compound verbs, names, numbers, units) |
| Editing | Text/timing edit, merge/split, search/replace, multi-select, undo/redo, playhead sync |
| Styling & animation | Full typographic control, RTL layout, preset animation library (fade/pop/karaoke/typewriter/etc.), user-defined presets |
| AE integration | Individual/single text layers, Essential Graphics, shape backgrounds, exact timeline sync |
| Import/export | Audio/video import incl. active-comp audio; SRT/ASS/VTT/TXT/JSON/CSV export |
| Presets | Built-in platform presets (TikTok/YouTube/Netflix/etc.) + save/import/export/share |
| Performance | Multi-threaded, GPU-accelerated, low-RAM, background workers, incremental processing |
| UI | Adobe-styled dockable panel, dark/light, live preview, keyboard shortcuts |

This is treated as the full target backlog, not a v1 cut. Phase-by-phase
implementation order (Phases 4–10) will build toward it incrementally, but
every phase's *output* must be production-quality for the slice it covers —
no stub/mock modules left permanently in place.

## 3. Hard Constraints

- **Fully offline at runtime.** No calls to any cloud STT/NLP/translation API,
  ever, including as a fallback.
- **Local models only.** Whisper weights (large-v3, with room to add
  distil/turbo variants later) ship or are downloaded once and cached locally;
  no per-request network dependency.
- **GPU optional, not required.** Must run acceptably on CPU-only machines;
  CUDA is an acceleration path, not a hard dependency.
- **Persian-first, extensible.** The NLP and segmentation modules are Persian-
  specialized now, but interfaces must not hardcode Persian in a way that
  blocks adding other languages later (see §6 model-swap requirement).
- **Commercial-grade code quality.** TypeScript strict mode, tested, documented,
  no placeholder logic left in shipped modules.

## 4. Platform Decision Needed: UXP vs CEP

The brief prefers UXP but allows CEP "only if absolutely necessary." This is
the single biggest architectural fork and belongs in Phase 2, but the
trade-off needs to be flagged now because it changes what's feasible at all:

- **UXP** (After Effects added UXP support starting ~AE 24.x/2024): modern,
  future-proof, Node-free sandboxed JS runtime, no direct Node.js APIs in the
  panel itself — talking to a local Python engine requires UXP's
  child-process/socket capabilities, which are more restricted than CEP's.
- **CEP**: has a full Node.js runtime inside the panel (via `node_modules` in
  the extension), making it far simpler to spawn/manage a local Python
  subprocess, use `worker_threads`, SQLite, filesystem access, etc. Every CEP-
  based AE subtitle tool on the market today (including Auto Subtitle) uses
  this for exactly that reason.
- Given the requirement for a persistent local Python/Faster-Whisper backend
  process, worker threads, SQLite, and heavy filesystem I/O, **CEP is very
  likely the pragmatic choice** despite the brief's stated preference, unless
  we restrict the target to AE versions new enough for UXP's expanded native
  APIs and accept a thinner IPC bridge. This will be formally decided and
  justified in Phase 2 — flagging it now so the decision is explicit rather
  than silently defaulting.

## 5. External Dependencies to Confirm

- Faster-Whisper + CTranslate2 (Python, MIT/permissive) — needs a bundled or
  first-run-installed Python environment, since AE users won't have Python.
- FFmpeg — bundled binary for audio extraction/transcoding.
- SQLite — local project/session/preset storage.
- Model distribution: Whisper large-v3 is ~3 GB. Packaging/download-on-first-
  run strategy needs a decision (bundle vs. first-launch fetch to a local
  cache, still offline-capable after that point).

## 6. Model-Swap Requirement

The brief requires that future AI models be swappable without rewriting the
app. This means the speech-engine module must sit behind a stable interface
(e.g. `ITranscriptionEngine`) with Faster-Whisper as the first concrete
implementation — not call CTranslate2/Whisper APIs directly from UI or
subtitle-engine code.

## 7. Non-Goals (for now, unless corrected)

- Real-time/live captioning during recording — brief describes processing of
  existing audio/video, not a live mic pipeline (streaming recognition refers
  to streaming *processing* of a file, not live capture).
- Translation to other languages — multi-language support means recognizing
  other input languages later, not translating Persian output.
- Cloud sync, licensing/DRM, or marketplace packaging mechanics — "commercially
  sellable" is treated as a code-quality/architecture bar, not a request to
  build a license-key server.

## 8. Repository Placement

Per your direction, this is being developed as a self-contained new project
at `ae-persian-subtitles/` inside the existing `MotoVerse` repository, isolated
from the existing motorcyclist-app files (`index.html`, `motofix.html`,
`motosanj.html`, `mototype.html`), which remain untouched.

## 9. Open Questions Before Phase 2

1. **UXP vs CEP** — confirm the CEP recommendation above, or require UXP even
   with a thinner backend bridge.
2. **Target AE versions** — minimum After Effects version to support (affects
   available UXP APIs and CEP CSXS version).
3. **OS scope** — Windows only, macOS only, or both (affects CUDA path, Python
   packaging, FFmpeg binaries).
4. **Model packaging** — bundle Whisper large-v3 in the installer (~3 GB+) vs.
   first-run download into a local cache (still 100% offline after that).
5. **Distribution format** — ZXP/UXPX package, installer script, or manual
   folder install for now (licensing/store submission is out of scope unless
   you say otherwise).

---

**Next step (Phase 2, on approval):** software architecture — module
boundaries, the UXP/CEP decision finalized, IPC design between the panel and
the local Python engine, data model for projects/subtitles/presets, and the
folder structure from the brief adapted to that architecture.
