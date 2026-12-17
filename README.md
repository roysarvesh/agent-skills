# agent-skills

A unified repository of production-ready [Agent Skills](https://agentskills.io) (`SKILL.md`) organized under `.agents/skills/`.

## Included Skills

| Skill | Description |
| :--- | :--- |
| `prompt-context-optimizer` | Automatically harnesses coding agents and optimizes user prompts and working context on every coding request. |
| `codebase-delta-evaluator` | Evaluates codebase changes between a baseline commit and head commit across correctness, architecture, security, and tests. |
| `rea-video` | Reverse-engineers reference videos into a structured `STYLE_BIBLE.md` covering pacing, color palette, typography, lighting, and audio dynamics. |
| `shot-director` | Cinematography and camera rigging reference library of 22+ smooth camera moves for 3D and 2D motion graphics. |
| `threejs-director` | Rules for Three.js WebGL scenes — rim/edge lighting, glassmorphism/liquid-glass shaders, environment reflections, 60 FPS lock, and post-processing bloom. |
| `watch` | Frame-by-frame video forensics using `ffmpeg` and `ffprobe` to extract keyframes, measure cut frequency, camera pacing, and audio dynamics. |
| `webapp-testing` | Serves animations locally via Node, captures frame sheets across timestamps, and inspects for clipped text, washed-out highlights, or dropped frames. |

## Directory Structure

```text
.agents/skills/
├── codebase-delta-evaluator/
│   └── SKILL.md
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

## Usage

Copy `.agents/skills/` into your project root or global agent skills directory (e.g., `~/.agents/skills/`).
