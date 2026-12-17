---
name: webapp-testing
description: Serve animations locally via Node, capture frame sheets across timestamps, and inspect for clipped text, washed-out highlights, or dropped frames.
---
# Webapp Testing — Automated Visual QA

## Workflow
1. **Serve Locally**: Start a local static/dev server via Node (`npx serve` or `vite`) using `IsDaemon: true`.
2. **Capture Contact Sheet**:
   - Capture 16–20 frames evenly spaced across the timeline (or use headless browser / deterministic frame-stepping).
   - Assemble into a contact sheet with `ffmpeg`:
     ```bash
     ffmpeg -i "frames/frame_%04d.png" -vf "tile=4x5:padding=8:color=black" contact_sheet.png
     ```
3. **Inspect**:
   - Check for clipped or overlapping typography.
   - Check for washed-out highlights or unreadable contrast.
   - Verify smooth 60 FPS timing and zero transition seams.