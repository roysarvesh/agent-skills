# Agent Skills

A unified repository of production-ready [Agent Skills](https://agentskills.io) (`SKILL.md`) organized under `.agents/skills/`.

---

## Directory Structure

```text
.agents/skills/
├── codebase-delta-evaluator/
│   ├── SKILL.md
│   ├── assets/
│   ├── references/
│   └── scripts/
├── prompt-context-optimizer/
│   └── SKILL.md
├── rea-video/
│   └── SKILL.md
├── shot-director/
│   └── SKILL.md
├── threejs-director/
│   └── SKILL.md
├── watch/
│   └── SKILL.md
└── webapp-testing/
    └── SKILL.md
```

---

## AI Video Production & Director Skills

A modular suite of 5 agent skills for end-to-end, timeline-free AI video production—covering reference video forensics, style bible synthesis, cinematography & camera rigging, Three.js WebGL shader/lighting direction, and automated visual QA.

### 1. `watch` — Frame-by-Frame Video Forensics
- **Purpose**: Download reference videos and inspect them frame-by-frame to extract quantitative pacing, cut intervals, and audio dynamics.
- **Trigger Conditions**: Use when analyzing reference clips or inspecting rendered video drafts for timing, resolution, and audio levels.
- **Features**:
  - High-resolution video downloading via `yt-dlp`.
  - Stream/format metadata probing (`ffprobe` JSON output for resolution, FPS, duration, audio channels).
  - Keyframe extraction at configurable FPS (`ffmpeg`).
  - Automated scene-cut detection (`gt(scene,0.3)`) and audio dip/silence identification.

### 2. `rea-video` — Reference Video Reverse Engineering
- **Purpose**: Synthesize forensic observations from `watch` into a structured `STYLE_BIBLE.md` production spec.
- **Trigger Conditions**: Use during Phase 1 (Style Forensics) before writing scripts or storyboards.
- **Features**:
  - Standardized `STYLE_BIBLE.md` template covering Format & Specs, Pacing & Rhythm, Color & Lighting (hex palette, contrast, bloom), Typography & UI, and Audio & Foley.
  - Explicit **"What NOT to Do"** anti-pattern section to prevent cheap linear fades, generic templates, and unmotivated camera shakes.

### 3. `shot-director` — Cinematography & Camera Rigging
- **Purpose**: Provide a standardized vocabulary and rigging reference for 3D and 2D motion graphics.
- **Trigger Conditions**: Use when authoring `STORYBOARD.md` or implementing camera paths.
- **Features**:
  - **22+ named camera moves**: Slow Dolly-In, Dolly-Out Reveal, Orbital Sweep, Whip Pan, Push-In (Punch), Rack Focus, Continuous Single-Take, Crane Up/Down, Lateral Truck, Dutch Tilt, Vertigo/Dolly Zoom, Overhead Bird's Eye, Low-Angle Hero, Macro Fly-Through, Snap Zoom, Handheld Micro-Drift, Pendulum Arc, Spiral Ascent, Match-Cut Pan, Static Lock-Off, and Pull-Focus Whip.

### 4. `threejs-director` — 3D & Shader Lighting Rules
- **Purpose**: Enforce high-craft WebGL rendering standards for Three.js scenes.
- **Trigger Conditions**: Use when building 3D/glassmorphic UI worlds, product reveals, or WebGL motion scenes.
- **Features**:
  - **60 FPS Lock**: Deterministic `t = frame / 60` stepping with zero per-frame allocations in `render()`.
  - **Studio Rim/Edge Lighting**: Key + rim/edge light separation + `PMREMGenerator` / `RoomEnvironment` reflections.
  - **Liquid Glass / Frosted UI**: `MeshPhysicalMaterial` (`transmission`, `roughness: 0.08–0.2`, `ior: 1.45–1.52`).
  - **Controlled Bloom**: `EffectComposer` + `UnrealBloomPass` with high threshold (`0.85+`) and low strength (`0.25–0.45`) to preserve text legibility.
  - **Color Management**: `THREE.SRGBColorSpace` + `ACESFilmicToneMapping`.

### 5. `webapp-testing` — Automated Visual QA
- **Purpose**: Serve animations locally and inspect rendered frames before final MP4 export.
- **Trigger Conditions**: Use during QA/verification of any web-based animation or 3D scene.
- **Features**:
  - Local Node static/dev serving (`npx serve` / `vite`).
  - 16–20 frame contact-sheet generation via `ffmpeg` (`tile=4x5`).
  - Checklist for clipped/overlapping typography, washed-out highlights, and transition seams.

---

## Coding & Engineering Workflow Skills

### 6. `prompt-context-optimizer` — Always-On Prompt & Context Harness
- **Purpose**: Automatically harness the coding agent and optimize the user's prompt and working context on every coding request without requiring explicit manual invocation.
- **Trigger Conditions**: Automatically activates at the start of every coding, debugging, refactoring, architecture, testing, or build prompt—even when the user does not mention prompt engineering or context optimization.
- **Features**:
  - **Intent & Ambiguity Check**: Infers target language, framework, package manager, and test runner from repo files; identifies edge cases and non-goals; fast-paths trivial fixes without stalling.
  - **Context Hygiene**: Targets exact files, symbols, logs, and tests while avoiding unrelated context bloat, and states assumptions explicitly.
  - **Execution Harness**: Structures non-trivial tasks into a tight plan, keeps diffs strictly scoped, and verifies against existing tests, types, and lints.
  - **Output Rules**: Zero meta-bloat on obvious fixes; includes a concise **Refined Task & Context** summary only for ambiguous, multi-file, or high-risk tasks.

### 7. `codebase-delta-evaluator` — Commit & Branch Delta Auditing
- **Purpose**: Evaluate codebase changes by comparing an earlier baseline commit (`base_sha`) against a present head commit (`head_sha`) across correctness, architecture, security, and test verification.
- **Trigger Conditions**: Use after any `git push` in GitHub Actions or when asked to audit a commit range, branch diff, or pre-push regression risk.
- **Features**:
  - **Automated Delta Extraction**: Bundled Python scripts (`extract_delta.py`, `evaluate_delta.py`, `run_repo_checks.py`) to parse diffs and run repository checks.
  - **Structured Rubric & Schema**: Evaluates behavioral correctness, architecture & maintainability, security & secrets hygiene, and test coverage against `references/evaluation-rubric.md` and `references/report-schema.md`.
  - **Ready-to-Use Report Templates**: Generates structured Markdown reports (`assets/report.md.tmpl`) and GitHub Actions step summaries (`assets/step-summary.md.tmpl`).

---

## Prerequisites

For the AI Video Production & Director Skills:
- `yt-dlp`
- `ffmpeg` & `ffprobe`
- `python3` + `edge-tts`
- `node` (v22+) & `npm` / `npx`

For `codebase-delta-evaluator`:
- `python3` & `git`

## Installation

Copy the `.agents/skills/` directory into your project root or your global agent skills directory (e.g., `~/.agents/skills/`).
