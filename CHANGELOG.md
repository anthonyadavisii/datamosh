# Changelog

Times are US Central. Versions 1–11 were rebuilt from the original edits and checked: v4 matches a saved copy byte for byte, and v11 matches the version that was live.

## v16 — 2026-12-20 15:35
- New **Picture** controls in the Glitch panel: **Brightness**, **Contrast**, **Exposure** (in EV) and **Saturation**, all at "no change" by default.
- They act on the final picture, before the color look, and don't change how moshing behaves. Reset settings covers them; Randomize leaves them alone.
- Same change as v6.6 on the `claude/v6-keyboard` branch.

## v15 — 2026-12-20 13:45
- New sound effects, all at 0 by default: **Echo** (mix, time, feedback), **Filter** (muffled ↔ thin), **Distortion**, **Bitcrusher**, **Noise** (hiss and crackle).
- New **Sound links** panel, all off by default. They never change what MOSH, Bloom, Freeze or pause do:
  - **Bloom stutter**: while Bloom is held, the sound repeats its last slice (adjustable length).
  - **Mosh crunch**: while moshing, the sound gets crunchy (adjustable amount).
  - **Freeze drone**: while frozen, a tiny slice of sound loops into a steady hum instead of silence.
  - **Tape stop**: on pause or freeze, the sound winds down like a tape losing power.
- Reset settings covers the new controls; Randomize leaves sound alone.
- Same change as v6.5 on the `claude/v6-keyboard` branch.

## v14 — 2026-12-20 12:30
- Pressing Bloom (B or the button) turns MOSH on and keeps it on after you let go, so Bloom can restart a mosh. Holding still repeats the current motion; M turns mosh off.
- Same change as v6.4 on the `claude/v6-keyboard` branch.

## v13 — 2026-12-20 12:25
- Holding Bloom (B or the button) turns moshing on even if MOSH was off; letting go turns it back off. If MOSH was already on, Bloom leaves it on. Pressing M while holding Bloom takes over.
- Keyframe (K or the button) still snaps to a clean frame, and now also unfreezes and starts playback if paused (resuming a paused recording).
- Same change as v6.3 on the `claude/v6-keyboard` branch.

## v12 — 2026-12-20 11:55
- Shortcut keys (M, B, K, F, R, Space, ← →) work wherever focus is. Before, a focused dropdown ignored them, and B or K jumped its selection.
- Dropdowns let go of focus after a change. Space no longer also clicks a focused button. Bloom lets go if the window loses focus.
- Arrow keys still move a slider when that slider has focus.
- Same fix as v6.1 on the `claude/v6-keyboard` branch, ported to the main line.

## v11 — 2026-12-20 01:03
- Auto-mosh strength can go down to 0% (no smear at cuts). Low values give a quick flicker.

## v10 — 2026-12-20 00:50
- The strength fade applies only to auto-mosh at cuts. Manual MOSH and Keyframe hold without fading again.
- Added "Fade manual mosh too" (off by default).
- The fade speed no longer depends on the clip's frame rate.

## v9 — 2026-12-20 00:31
- Added a mosh strength slider: below 100%, the smear fades back to the clean picture.
- Seeking jumps cleanly by default; "Mosh when seeking" brings back the smear.
- **Side effect:** the fade also weakened the keyframe trick (fixed in v10).

## v8 — 2026-12-20 00:20
- Seek bar across all clips, with arrow keys to skip 2 s.
- Seeking counted as a cut and smeared (changed in v9).

## v7 — 2026-12-20 00:18
- Restart keeps the moshed picture when MOSH is on (before, Restart always started clean).
- Output resizes when you swap to a clip of a different shape; portrait clips use the width setting as their height.

## v6 — 2026-12-20 00:06
- Reset settings and Randomize buttons.

## v5 — 2026-12-19 23:48
- Freeze (F): holds the picture while recording keeps going. Bloom still pours while frozen.

## v4 — 2026-12-19 23:25
- Pause and resume a recording with Space or the Pause rec button. Paused time is left out of the file.

## v3 — 2026-12-19 21:45
- Loop clips (record past the end of the last clip).
- Per-clip reverse (⇄), with reversed audio.
- Reverb (amount and room size).
- Color looks: black & white, noir, inverted, cyberpunk, vaporwave, thermal, Matrix green, sepia, posterize, RGB split.

## v2 — 2026-12-19 21:21
- Fixed a crash that could leave the preview blank.
- Clips start muted if the browser blocks autoplay; a message explains clips the browser can't decode.

## v1 — 2026-12-19 21:16
- First version: block-motion datamosh, MOSH, Bloom, Keyframe, auto-mosh at cuts, demo footage, recording and saving.
