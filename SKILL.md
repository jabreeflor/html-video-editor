---
name: html-video-editor
description: A self-contained browser-based video editor. Use this skill whenever the user wants to edit a video file — trim, cut, splice, speed up/slow down, join clips — or mentions "video editor", "edit video", "splice", "speed up video", "cut video", "trim video", or asks for a quick way to chop a clip without installing software. Also use when the user provides a path to a video file and wants to do anything editing-adjacent. The skill drops a polished HTML editor (RUSHCUT) into the user's working directory, optionally preloaded with their video, and opens it in the browser so they can edit interactively and export.
---

# HTML Video Editor

This skill delivers a single-file HTML video editor (RUSHCUT) to the user's working directory. The editor runs entirely in the browser — no install, no upload, no account. It supports trimming, multi-segment splicing, speed adjustment (0.25×–4×), drag-to-reorder clips, and export to WebM.

## When to use this skill

Invoke whenever the user's request involves editing a video file. That covers the obvious phrasings ("edit this video", "I want to trim/cut/splice/speed up my video") but **also** covers implicit cases — if the user says "I have a video at ~/Movies/foo.mp4 and I want to grab a few clips from it", that's this skill.

Do not use this skill for:
- Converting formats (use `ffmpeg` directly).
- Generating video from scratch (image sequences, slideshows).
- Remote/cloud editing of videos the user cannot access locally.

## How to use it

The editor is at `${CLAUDE_PLUGIN_ROOT}/assets/editor.html` (single HTML file; all CSS + JS inlined; fonts loaded from Google Fonts CDN).

### Step 1 — Copy the editor to the user's workspace

Choose a directory to write into:
- Prefer the directory that contains the user's video, or
- Fall back to the user's current working directory.

Copy the editor file and rename it so the user can recognize it. Name suggestion: `rushcut.html`.

```bash
cp "${CLAUDE_PLUGIN_ROOT}/assets/editor.html" "<target-dir>/rushcut.html"
```

### Step 2 — Serve it locally (required)

Opening from `file://` works for drag-drop, but passing a video path via URL parameter (see Step 3) requires an HTTP origin because browsers block cross-origin media loading. So serve the directory.

```bash
cd "<target-dir>" && python3 -m http.server 8765
```

If the user specified a port or has one in use, pick a different one (e.g., 8766, 8767). Keep the server running in the background (`&` or a separate shell), and tell the user to stop it with Ctrl+C when they're done.

### Step 3 — Open the editor in the browser

**If the user provided a video path**, percent-encode the path and pass it as `?src=` so the editor auto-loads it:

```bash
# Example — user said: edit ~/Movies/demo.mp4
open "http://localhost:8765/rushcut.html?src=demo.mp4"
```

The `src` parameter must be a URL reachable from the page's origin. The simplest pattern: put the video in the same directory as `rushcut.html`, then use just the filename. If the video lives elsewhere, symlink it next to `rushcut.html`:

```bash
ln -sf "/absolute/path/to/demo.mp4" "<target-dir>/demo.mp4"
```

**If the user did not provide a video path**, just open the editor — the drop zone lets them drag a video in or browse:

```bash
open "http://localhost:8765/rushcut.html"
```

### Step 4 — Tell the user what to do

Surface the essentials concisely:

- **Play / pause** — Space
- **Step one frame** — J/← and L/→ (Shift = 1 second)
- **Mark selection** — I (in), O (out)
- **Splice** — S (adds selection as a segment)
- **Speed** — slider in the right rail, or presets
- **Reorder segments** — drag them in the right-rail list
- **Export** — "Render & Export" button → downloads a WebM with all segments concatenated at their individual speeds

If they just want to trim: set I and O, press "Render & Export" (no splice needed — the selection is used as a single output clip).

## Technical notes

- **Format**: exports WebM (VP9 preferred, VP8/H264-in-WebM fallback). Audio: Opus.
- **No external dependencies at runtime** besides Google Fonts (cosmetic — editor works without them). No FFmpeg, no wasm. Pure browser APIs: HTML5 `<video>`, MediaRecorder, `captureStream()`, Canvas 2D.
- **Quality trade-off**: export re-records through MediaRecorder, which means one transcoding pass. Quality is bitrate-limited at 5 Mbps (adjustable in the file). This is a browser limitation — for frame-accurate lossless editing, use `ffmpeg` separately.
- **Supported input**: any format the user's browser can play (`<video>` native). On Chrome/Edge that includes MP4 (H.264), WebM, MOV, MKV (partial). Safari has narrower codec support.
- **Audio during playback** uses Web Audio routing through the `<video>` element; `playbackRate` affects audio pitch (no time-stretch).

## If something goes wrong

- **Editor opens but video doesn't load via `?src=`** → origin mismatch or the file isn't in the serve root. Symlink or copy the video next to `rushcut.html` and retry.
- **"Not a video file" on drop** → browser can't decode the codec. Ask the user to convert: `ffmpeg -i input.mov -c:v libx264 -c:a aac output.mp4`.
- **Export produces silent file** → the source video's audio track uses a codec `captureStream()` can't bridge. Pre-convert the source to H.264+AAC MP4 or VP9+Opus WebM.
- **Export is much longer than source** → speed > 1×; rendering is real-time + speed-inverse (a 60s clip at 0.5× takes 120s to render).

## File layout in the repo

```
html-video-editor/
├── SKILL.md              # this file
├── assets/editor.html    # the editor (single file, inlined)
├── README.md
├── demo.png              # screenshot of the UI
└── .gitignore
```
