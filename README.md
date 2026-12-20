# Datamosh

A browser datamoshing tool in a single HTML file. It fakes the classic codec glitch where keyframes are dropped and the motion of new footage drags the old picture along.

Open `index.html` in a browser, add video clips, and press **MOSH**.

## How it works

Real datamoshing deletes a video's keyframes, so the decoder keeps applying motion data to a stale picture. This tool simulates that in the browser:

1. Each frame is compared with the previous one in small blocks to estimate where each block moved (motion vectors).
2. While moshing, those vectors move blocks of the *displayed* picture instead of showing the real next frame.
3. **Residual** adds back a little of the new frame's detail, as a real codec would.

## Controls

| Control | Key | What it does |
|---|---|---|
| MOSH | M | Stop replacing the picture; let motion drag it |
| Bloom (hold) | B | Repeat the last motion instead of measuring new motion, so pixels pour outward |
| Keyframe | K | Snap back to the clean frame while staying in mosh mode |
| Freeze | F | Hold the picture while recording continues (v5+) |
| Play / Pause | Space | Also pauses and resumes a recording (v4+) |
| Record | R | Restart from the top and record to MP4 or WebM |
| Seek | ← → | Jump around the clip sequence (v8+) |

## Versions

Each version is a tagged commit (`v1` … `v11`). See [CHANGELOG.md](CHANGELOG.md). To get a specific version:

```
git checkout v4 -- index.html
```

Or open `https://github.com/anthonyadavisii/datamosh/blob/v4/index.html` and download it.
