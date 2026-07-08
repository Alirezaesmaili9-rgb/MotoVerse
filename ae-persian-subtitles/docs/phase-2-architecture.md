# Phase 2 — Software Architecture

**Project:** Offline Persian Auto-Subtitle Extension for Adobe After Effects
**Status:** Draft for approval — no source code has been written yet (folder
scaffolding is Phase 3, implementation starts Phase 4).

This document resolves the open questions from Phase 1, finalizes the
platform decision, and defines the system's module boundaries, process
topology, IPC protocol, data model, and design-pattern usage. Every later
phase implements a piece of what's described here — changing this later
means revisiting this doc, not silently drifting from it.

---

## 1. Decisions Carried Over From Phase 1

Since you asked to proceed, these were resolved with the pragmatic default
stated in Phase 1, and are now treated as fixed unless you object:

| Question | Decision | Why |
|---|---|---|
| UXP vs CEP | **CEP** (CSXS 11, targeting AE 2022+ / 23.0+) | Needs a persistent local Python subprocess, `worker_threads`, SQLite, and unrestricted filesystem access — CEP's embedded Node.js runtime gives this natively; UXP would require a much thinner, more fragile bridge for the same job. |
| OS scope | **Windows + macOS**, both x64 and Apple Silicon (arm64) | After Effects itself ships for both; CUDA acceleration is Windows/Linux-class GPUs only, macOS falls back to CPU (or Core ML in a future phase). |
| Model packaging | **Download-once-to-local-cache** on first run, not bundled in the installer | Keeps the installer small (~50–100 MB vs ~3 GB+); after the first download the app is 100% offline — this does not violate the offline requirement, since no runtime feature ever calls out to the network again, and the download step is clearly a one-time setup, not a runtime dependency. Ships with the option to instead sideload model files manually for fully air-gapped machines. |
| Distribution | **ZXP package** installed via ZXPInstaller/Anastasiy's Extension Manager, plus a bundled Python engine installer script | Standard CEP distribution path; no store/licensing infra built now. |

If any of these are wrong for your target audience (e.g., you need Linux, or
a fully air-gapped install with zero first-run download), say so before
Phase 3 and this doc gets revised.

## 2. Process Topology

Three long-lived processes, communicating over local sockets only — nothing
touches the network:

```
┌─────────────────────────────┐        WebSocket / IPC           ┌─────────────────────────────┐
│  CEP Panel (Chromium + Node) │ ───────────(localhost only)───── │  Python Engine (subprocess)  │
│  - UI (React/TS)             │                                  │  - Faster-Whisper            │
│  - Subtitle/Animation/Export │ ◄──────── progress / results ──── │  - Persian NLP               │
│    engines (TypeScript)      │                                  │  - FFmpeg orchestration      │
│  - SQLite (via Node)         │                                  │  - Hardware detection        │
└──────────────┬───────────────┘                                  └─────────────────────────────┘
               │ ExtendScript bridge (CSInterface.evalScript)
               ▼
┌─────────────────────────────┐
│  After Effects (.jsx host)  │
│  - Comp/layer creation      │
│  - Timeline sync            │
│  - Essential Graphics       │
└─────────────────────────────┘
```

- **CEP Panel process** owns all business logic that doesn't require Python:
  subtitle engine, Persian NLP orchestration (calls into the Python engine for
  the heavy NLP models, but owns the pipeline), animation engine, exporters,
  presets, settings, SQLite-backed history/undo. Written in TypeScript,
  bundled with a modern build (esbuild/Vite), running against CEP's Node
  runtime.
- **Python Engine** is a separate local subprocess, started and supervised by
  the panel (spawned once per session, health-checked, restarted on crash). It
  owns Faster-Whisper/CTranslate2, hardware detection (CUDA availability,
  VRAM), and FFmpeg invocation. It exposes a small, versioned JSON-RPC-style
  protocol over a local WebSocket (no HTTP framework needed, no
  internet-facing port — bound to `127.0.0.1` only, random ephemeral port
  negotiated at spawn time).
- **After Effects host** is only reachable through ExtendScript
  (`CSInterface.evalScript`), which is CEP's only channel into the AE object
  model. All AE-side logic (creating text layers, keyframes, Essential
  Graphics) lives in a thin `.jsx` layer that the panel calls as a remote
  procedure call — it holds no business logic itself, just AE API calls.

This keeps "the thing that can crash or be slow" (Python/Whisper) isolated
from "the thing that must stay responsive" (the panel UI) and from "the thing
that must never see untrusted logic" (the AE host).

## 3. Why a Separate Python Process (vs. pure TypeScript)

Faster-Whisper/CTranslate2 has no equivalent-fidelity Node.js/WASM port with
GPU support. Reimplementing Whisper inference in TS would sacrifice both
accuracy and the CUDA acceleration path — both are explicit non-negotiables
in Phase 1. So the Python engine is a permanent architectural component, not
a temporary shortcut, and it's treated as a first-class subsystem with its
own tests, versioning, and packaging story (Phase 4).

## 4. Module Boundaries (maps to Phase 3 folder structure)

| Module | Responsibility | Depends on |
|---|---|---|
| `speech-engine` | `ITranscriptionEngine` interface + Faster-Whisper implementation (Python side) and a thin TS client/proxy (panel side) | Python engine IPC |
| `persian-nlp` | Normalization, entity preservation, punctuation, digit style — pure functions/pipeline, no I/O | none (pure) |
| `subtitle-engine` | Segmentation, timing rules, merge/split logic, subtitle domain model | `persian-nlp` |
| `animation-engine` | Preset registry + custom preset authoring, resolves a subtitle cue → AE keyframe instructions | `subtitle-engine` (reads cues only) |
| `timeline` (AE bridge) | ExtendScript RPC layer: layer creation, Essential Graphics, keyframing | `animation-engine`, `subtitle-engine` output |
| `importer` | Media probing/extraction (delegates decoding to FFmpeg via Python engine) | `speech-engine` IPC |
| `exporter` | SRT/ASS/VTT/TXT/JSON/CSV serializers | `subtitle-engine` domain model |
| `presets` | Style + animation preset CRUD, import/export/share as JSON bundles | `database` |
| `settings` | User-configurable segmentation/styling defaults, persisted | `database` |
| `database` | SQLite repositories (projects, subtitle sessions, presets, settings) | none (leaf) |
| `workers` | Worker-thread pool for CPU-bound TS-side work (e.g. batch export, cache warmup) | none |
| `ui` / `components` | React/TS panel UI, editor, timeline preview | all of the above, via view-models only |
| `utils` | Cross-cutting helpers (logging, error types, IPC envelope helpers) | none (leaf) |

Dependency rule: arrows only point "inward" toward domain modules
(`subtitle-engine`, `persian-nlp`) — UI and infra (database, IPC, AE bridge)
depend on domain interfaces, never the reverse. This is what makes the
model-swap requirement (§6 of Phase 1) achievable: `speech-engine` is the only
module that knows Faster-Whisper exists.

## 5. Design Patterns — where and why (not decoration)

- **Clean Architecture / dependency rule** — described above; enforced via
  TS project references / lint rule banning inward-module imports from
  outer layers.
- **Repository pattern** — `database` module exposes
  `IProjectRepository`, `IPresetRepository`, `ISettingsRepository`; SQLite is
  the only implementation now, swappable later (e.g. for a shared-team
  backend) without touching callers.
- **Factory pattern** — `AnimationPresetFactory` builds a keyframe-instruction
  set from a preset name + subtitle cue; `TranscriptionEngineFactory` selects
  and instantiates the active `ITranscriptionEngine` implementation based on
  detected hardware and configured model.
- **Observer / Event Bus** — a single in-panel `EventBus` (typed pub/sub)
  carries cross-module events: `transcription:progress`, `subtitle:changed`,
  `export:completed`, etc. UI components subscribe rather than polling;
  decouples e.g. the progress bar from the transcription pipeline internals.
- **Command pattern** — every subtitle-editor mutation (edit text, retime,
  merge, split, delete) is a `Command` object with `do()`/`undo()`, pushed
  onto a history stack. This is what backs Undo/Redo/History cleanly instead
  of ad hoc state snapshots.
- **MVVM** — panel UI: React components are the View, thin `ViewModel`
  hooks/classes mediate between View and domain modules/EventBus, keeping
  React components free of business logic (testable without a DOM).
- **Dependency Injection** — a lightweight composition root (no heavy DI
  framework needed) wires concrete repositories/engines into view-models at
  panel startup; tests inject fakes for `ITranscriptionEngine`,
  `IProjectRepository`, etc.

## 6. IPC Protocol (Panel ↔ Python Engine)

- Transport: WebSocket over `127.0.0.1:<ephemeral-port>`, port passed to the
  panel via stdout handshake when the panel spawns the subprocess.
- Message envelope (versioned so the protocol can evolve):
  ```json
  { "v": 1, "id": "uuid", "type": "transcribe.start", "payload": { ... } }
  ```
- Supported operations (Phase 4 will define full payload schemas):
  `hardware.detect`, `model.ensureDownloaded`, `transcribe.start`,
  `transcribe.pause`, `transcribe.resume`, `transcribe.cancel`,
  `transcribe.progress` (server→client push), `nlp.normalize` (batch text
  cleanup delegated to Python where it shares infra with Whisper, e.g.
  tokenization).
- Backpressure/queueing: a single job queue in the Python engine; the panel
  submits jobs and receives `queued → running → progress* → completed|failed
  |cancelled` state transitions per job id — this is what Pause/Resume/Cancel
  and multi-file batch processing are built on.

## 7. Data Model (high level; full schema in Phase 4/6)

- **Project** — references an AE project/comp, holds one or more
  **Subtitle Sessions**.
- **Subtitle Session** — source media reference, transcription job metadata,
  ordered list of **Cues**.
- **Cue** — start/end time, raw Whisper text + word-level timestamps,
  NLP-normalized text, applied style preset, applied animation preset,
  edit history (via Command stack, not persisted verbatim — persisted as the
  resulting cue state plus an optional operation log for crash recovery).
- **Style Preset** / **Animation Preset** — named, shareable JSON documents,
  independent of any specific session.
- **Settings** — global + per-project overrides (CPS/WPM thresholds, digit
  style, RTL options, etc.).

Persisted in SQLite (`database` module); presets additionally exportable as
standalone `.json` bundle files for the Import/Export/Share requirement.

## 8. Error Handling & Resilience

- Python engine crash → panel detects socket close, surfaces a recoverable
  error via EventBus, offers restart-engine action; in-flight job marked
  `failed` with reason, not silently dropped.
- Structured logging on both sides (panel: leveled logger to a rotating local
  log file for support/debugging; Python: same, correlated by job id).
- All AE-host calls (ExtendScript) are wrapped with explicit success/error
  results — CEP's `evalScript` has no native exception propagation, so the
  bridge layer defines its own result envelope and never assumes success.

## 9. What Phase 3 Will Do With This

Phase 3 turns §4's module table into the actual repository folder structure
(TS project references per module, the Python engine's own package layout,
build tooling config) — structure only, still no business-logic
implementation.

---

**Next step (Phase 3, on approval):** concrete folder/project structure for
both the CEP panel (TypeScript) and the Python engine, plus the build/tooling
skeleton (package.json, tsconfig project references, Python packaging,
linting/testing config) that Phase 4 onward will fill in.
