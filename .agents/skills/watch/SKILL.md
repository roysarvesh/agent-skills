---
name: watch
description: Frame-by-frame video forensics using ffmpeg and ffprobe to extract keyframes, measure cut frequency, camera pacing, and audio dynamics from reference clips.
---
# Watch — Frame-by-Frame Video Forensics

Use this skill to inspect reference videos and rendered drafts frame by frame.

## Workflow
1. **Download Reference (if URL)**:
   ```bash
   yt-dlp -f "bestvideo[ext=mp4]+bestaudio[ext=m4a]/best[ext=mp4]/best" -o "refs/%(id)s.%(ext)s" "<URL>"
   ```
2. **Probe Metadata**:
   ```bash
   ffprobe -v quiet -print_format json -show_format -show_streams "<video_path>"
   ```
   Check resolution, FPS (`r_frame_rate`), duration, and audio sample rate/channels.
3. **Detect Scene Cuts & Extract Keyframes**:
   ```bash
   mkdir -p frames/
   ffmpeg -i "<video_path>" -vf "fps=2,scale=640:-1" "frames/frame_%04d.jpg"
   ```
   For scene-change detection:
   ```bash
   ffmpeg -i "<video_path>" -filter:v "select='gt(scene,0.3)',showinfo" -f null - 2>&1 | grep pts_time
   ```
4. **Analyze**:
   - **Cut Frequency**: Average seconds per shot, fastest cut, slowest hold.
   - **Camera Pacing**: Easing curves (fast-out/slow-in, linear drift, whip-pan).
   - **Color & Lighting**: Dominant palette, contrast ratio, rim/edge highlights.
   - **Audio Dips**: Identify silence/ducking beats right before key reveals.