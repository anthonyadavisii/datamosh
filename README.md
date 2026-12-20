# Datamosh (v6 line)

A browser datamoshing tool in a single HTML file. It fakes the classic codec glitch where keyframes are dropped and the motion of new footage drags the old picture along.

This is the **`claude/v6-keyboard` branch**: version 6 with keyboard, Bloom and sound changes on top (currently **v6.6**). It does not include the seek bar or the mosh strength fade from the main line (v7 and later). See [Branches](#branches).

## Getting started

1. Download `index.html` and open it in a browser (Chrome, Edge or Safari).
2. Add video clips with **+ Add video clips** or drop them on the preview. They play in order.
3. Click the tool once so the keyboard shortcuts reach it, then press **M** or hold **B**.

Without clips, the tool runs on built-in demo footage.

## How it works

Real datamoshing deletes a video's keyframes, so the player keeps applying motion data to a stale picture. This tool simulates that in the browser:

1. Each frame is compared with the previous one in small blocks to estimate where each block moved (motion vectors).
2. While moshing, those vectors move blocks of the picture on screen instead of showing the real next frame.
3. **Residual** adds back a little of the new frame's detail, as a real codec would.

A mosh looks strongest when the motion doesn't match the picture, such as right after a cut between clips. A shot moshed onto its own first frame looks almost normal, because its motion moves that frame along correctly.

## Controls

| Key | Button | What it does |
|---|---|---|
| **M** | MOSH | Turn moshing on or off |
| **B** | Bloom | Turns MOSH on and keeps it on. While held, repeats the current motion instead of measuring new motion, so pixels pour outward |
| **K** | Keyframe | Snap back to the clean frame while staying in mosh mode. Also unfreezes and starts playback if paused |
| **F** | Freeze | Hold the picture while recording keeps going |
| **Space** | Pause / Play | Also pauses and resumes a recording; paused time is left out of the file |
| **Enter** | Record | Start from the top and record; press again to stop |
| **R** | Randomize | Random color look and glitch settings |
| **D** | Reset settings | Color, glitch and sound settings back to default |
| | Restart | Back to the first clip |

Shortcuts work wherever focus is, including after using a dropdown or slider.

### Clips
- **⇄** plays a clip backwards, picture and sound. Longer clips take a moment to prepare.
- **↑ ↓ ✕** reorder or remove a clip.
- **Loop clips** keeps playing (and recording) until you press Stop.

### Color
Black & white, high-contrast noir, inverted, cyberpunk, vaporwave, thermal, Matrix green, sepia, posterize and RGB split, with a **Strength** slider.

### Glitch
| Setting | What it does |
|---|---|
| Auto-mosh at every cut | Moshes automatically for a set time when one clip cuts to the next |
| Auto-mosh length | How long that lasts |
| Motion gain | Makes blocks slide further than the real motion |
| Residual | 0 is a pure smear; higher lets the new shot's detail bleed through |
| Search range | How far it looks for motion; higher catches fast moves but runs slower |
| Block size | 8 px (fine) to 32 px (chunky) |
| Output width | 640, 960 or 1280 |

**Picture** (end of the Glitch panel), all at "no change" by default. They act on the final picture, before the color look, and don't change how moshing behaves:

| Setting | Range |
|---|---|
| Brightness | −100% to +100% |
| Contrast | −100% to +100% |
| Exposure | −2 to +2 EV; each step of 1 doubles or halves the light |
| Saturation | 0% (black and white) to 200% (extra vivid) |

### Sound
Sound starts after you press Play or Record, and everything here is included in recordings. All effects are at 0 by default.

| Setting | What it does |
|---|---|
| Reverb, Room size | A smooth wash of space, and how long it rings out |
| Echo, Echo time, Echo feedback | Repeating echoes; near the top of feedback they keep building |
| Filter | Left muffles the sound, right thins it out |
| Distortion | Overdrive to blown-out speaker |
| Bitcrusher | Lo-fi digital grit |
| Noise | Hiss and crackle |

### Sound links
Sound effects that follow the picture controls, all off by default. They never change what MOSH, Bloom, Freeze or pause do.

| Checkbox | What it does |
|---|---|
| Bloom stutter | While Bloom is held, the sound repeats its last slice, like a skipping CD. **Stutter length** sets the slice |
| Mosh crunch | While moshing, the sound gets crunchy, then clears when the picture is clean. **Crunch amount** sets how much |
| Freeze drone | While frozen, a tiny slice of sound loops into a steady hum instead of silence |
| Tape stop | On pause or freeze, the sound winds down like a tape losing power |

Reset settings (D) covers all of these and the Picture controls. Randomize (R) leaves sound and Picture alone.

## Recording

Recordings save as MP4 or WebM, depending on the browser, at 30 fps with the clips' audio and effects. You can change settings, toggle MOSH, Bloom, Freeze or Randomize mid-recording; everything you see is recorded.

## Versions

| Version | Commit | Change |
|---|---|---|
| v6.6 | [b716b81](https://github.com/anthonyadavisii/datamosh/commit/b716b81) | Brightness, contrast, exposure and saturation |
| v6.5 | [6a36e0c](https://github.com/anthonyadavisii/datamosh/commit/6a36e0c) | Sound effects and Sound links |
| v6.4 | [26bd4c5](https://github.com/anthonyadavisii/datamosh/commit/26bd4c5) | Bloom turns mosh on and keeps it on |
| v6.3 | [53e78c2](https://github.com/anthonyadavisii/datamosh/commit/53e78c2) | Bloom turns mosh on while held; Keyframe also unfreezes and plays |
| v6.2 | [23c620b](https://github.com/anthonyadavisii/datamosh/commit/23c620b) | R randomizes, D resets settings, Enter records |
| v6.1 | [5ee4374](https://github.com/anthonyadavisii/datamosh/commit/5ee4374) | Shortcut keys work wherever focus is |
| v6 | [10cc0c8](https://github.com/anthonyadavisii/datamosh/commit/10cc0c8) | Reset settings and Randomize buttons |
| v5 | [b04b5cd](https://github.com/anthonyadavisii/datamosh/commit/b04b5cd) | Freeze |
| v4 | [60578c1](https://github.com/anthonyadavisii/datamosh/commit/60578c1) | Pause and resume recording |
| v3 | [a55cd57](https://github.com/anthonyadavisii/datamosh/commit/a55cd57) | Loop, reverse, reverb, color looks |
| v2 | [f9af59f](https://github.com/anthonyadavisii/datamosh/commit/f9af59f) | Fix for a blank preview; autoplay handling |
| v1 | [f6606fd](https://github.com/anthonyadavisii/datamosh/commit/f6606fd) | First version |

To get any version's file, open its commit, click **Browse files**, open `index.html` and use **Download raw file**.

## Branches

| Branch | Line | Has |
|---|---|---|
| `claude/v6-keyboard` (this one) | v6.x | Everything above |
| `main` | v7 and later | Also a seek bar with arrow-key skipping, auto-mosh strength (fade back to clean), clean seeking, resizing for portrait clips; see its CHANGELOG |
