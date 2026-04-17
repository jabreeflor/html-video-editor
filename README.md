# RUSHCUT — HTML Video Editor

A single-file, dependency-free video editor that runs in the browser. Trim, splice, speed up, cut, reorder clips, and export — no install, no upload, no account.

![RUSHCUT screenshot](demo.png)

## What this is

This repository is a **[Claude Code skill](https://docs.claude.com/en/docs/claude-code/skills)**. When installed, it gives Claude the ability to spin up a polished local video editor on demand — the user drops in a video (or provides a path), Claude copies the editor into their workspace, serves it via a local HTTP server, and opens it in the browser with the video preloaded.

The editor itself (`assets/editor.html`) is a standalone HTML file that works on its own without Claude — just open it and drag a video in.

## Features

- **Trim** — set in/out markers with `I`/`O`, export a clean subclip
- **Splice** — build a program timeline from multiple segments, drag to reorder
- **Speed** — 0.25× to 4×, per-segment (slo-mo one clip, speed-ramp another)
- **Frame-accurate stepping** — `J`/`L` and `←`/`→` for single frames, Shift for one-second jumps
- **Scrubbing** — click-and-drag anywhere on the source timeline
- **Keyboard-first** — every operation has a shortcut, hover the `?` badge for the cheat sheet
- **Export** — WebM (VP9/VP8/Opus), 5 Mbps, concatenates all segments at their respective speeds

## Getting started (using the editor directly, no Claude required)

1. Clone the repo.
2. From the repo root: `python3 -m http.server 8765`
3. Open [http://localhost:8765/assets/editor.html](http://localhost:8765/assets/editor.html) in Chrome/Edge.
4. Drag a video onto the canvas, or browse a local file.

You can also pass a video via URL: `?src=filename.mp4` — the file must be reachable from the server root.

## Using as a Claude Code skill

Install into your user-level skills directory:

```bash
git clone https://github.com/jabreeflor/html-video-editor.git \
  ~/.claude/skills/html-video-editor
```

Or add it to a specific project:

```bash
mkdir -p .claude/skills
git clone https://github.com/jabreeflor/html-video-editor.git \
  .claude/skills/html-video-editor
```

Then ask Claude things like:

- "Edit the video at `~/Movies/demo.mp4`"
- "I need to cut a 10-second clip out of `big.mov`"
- "Splice together three sections of this recording"
- "Speed up the middle of this video by 2x"

Claude will invoke the skill, copy the editor next to your video, serve it locally, and open it in the browser with your video preloaded.

## Keyboard shortcuts

| Key        | Action                     |
| ---------- | -------------------------- |
| `Space`    | Play / pause               |
| `J` · `L`  | Step back / forward 1 frame |
| `←` · `→`  | Step 1 frame               |
| `Shift+← →`| Jump 1 second              |
| `I`        | Set IN at playhead         |
| `O`        | Set OUT at playhead        |
| `S`        | Splice (add segment)       |
| `X`        | Clear selection            |
| `Home`     | Jump to start              |
| `End`      | Jump to end                |

## Technical notes

- **Output format**: WebM (VP9+Opus preferred, with VP8 and H.264-in-WebM fallbacks). For MP4 output, transcode afterwards with `ffmpeg -i output.webm -c:v libx264 -c:a aac output.mp4`.
- **Input formats**: anything the browser's `<video>` element can play (MP4/H.264, WebM, MOV/H.264 on Chrome, etc.). Safari has the narrowest support.
- **Rendering**: real-time via `MediaRecorder` + Canvas capture. A 60-second clip at 0.5× playback takes ~120s to render. The trade-off buys you zero dependencies — no FFmpeg.wasm, no 30 MB download.
- **Audio**: preserved through `captureStream()`, routed into the recorder alongside the canvas video track. Note that `playbackRate` changes audio pitch (no time-stretch).
- **No data leaves your machine.** The entire editor is client-side.

## Design

Inspired by the terminal/industrial aesthetic of color-grading suites — deep graphite, amber phosphor accents for active state (in-points, playhead, speed HUD), coral for exit markers, teal for composed segments. Typography is all-mono: Martian Mono for display chrome, JetBrains Mono for timecodes and meta.

## License

MIT
