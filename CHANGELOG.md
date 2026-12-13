# Changelog

Each entry says **what** changed and **why**. The git history is the source of truth for dates and contents: every row below was checked against the commits listed in the "Commits" column. Entries marked *design* come from the team's own reasoning, not from a user test. Nothing here is a measured result unless it says so.

**Version naming.** `v0.x` are early snapshots saved in [`archive/`](archive/); each archive file is the code as committed at that moment. `v1.0` is the first complete release (8 Dec), `v2.0` the update of 11 Dec, `v2.1` the final version. The browser title of the archived files was not renamed, so some archive titles still say "v0.5" or "v1.0": the file name and this table are the reference.

| Version | Date | Commits | What changed | Why |
|---|---|---|---|---|
| v0.2 | 2026-12-06 | d763ca7, 759f400 | Camera, COCO-SSD detection (`lite_mobilenet_v2`, threshold 0.55), HRTF panning, distance from box size, 8 sound groups with provisional timbres, pentatonic scale, high-contrast UI, `?debug=1` panel, `?lab=1` Sound Lab; then AudioContext errors shown in the debug panel | First version for internal test 1 (design). v0.0 and v0.1 were not published separately: the code was generated as one complete file. `archive/index-v0.2.html` is a copy of d763ca7 |
| v0.4 | 2026-12-08 | f19d413, d2628f9 | Object tracking across frames (same category, nearby center; disappears after 6 frames without detection), smoothing of volume/panning/pitch with `setTargetAtTime` | Sound popped on and off when an object vanished for one frame (design) |
| v0.5 | 2026-12-08 | 005de9b, 3e16ef2 | Max 3 simultaneous voices with 20% hysteresis, "Ascolta / Pausa" button, "Dimmi cosa c'e'" button speaking the 3 closest objects | Too many simultaneous sounds are tiring; users need a way to ask for words (design, to confirm in Round 1) |
| v0.6 | 2026-12-08 | e348d88, 74a0355 | Settings panel with "repeat safety notice" button, spoken safety notice at start, more controls sized to 64 px | Accessibility for VoiceOver / TalkBack (design) |
| v0.7 | 2026-12-08 | abbc684, ddf847c | No-camera demo (40 s simulated scene, always labelled) | Judges and testers can try the app without a camera (design) |
| v0.8 | 2026-12-08 | 5448abe, a5778ab | First attempt at Italian/English text. **This snapshot is broken**: the script is cut off in the middle. Kept as evidence | The page loaded but did not work; see v1.0 |
| v1.0 | 2026-12-08 | 0d61f1d, 88c0a4e (PR #1) | "Fix broken page caused by truncated script". Restored the last working version (the v0.7 code), so the Italian/English text of v0.8 was **not** part of this release | Page broken by the truncated script (PR title) |
| v2.0 | 2026-12-11 | 53976c6, 5c2055a | Italian/English interface with language toggle in Settings (re-done after v0.8); model input reduced to 320x240, adaptive detection interval, detection paused when the tab is hidden, timings in `?debug=1` | Testers and judges use both languages (design). Speed on phones: to be confirmed on real devices, no measurement recorded yet |
| v2.1 | 2026-12-12 to 13 | 155295e, later commits | `?debug=1` overlay no longer intercepts taps on the buttons (155295e). Final fixes of 13 Dec: (a) a speech error (`synthesis-failed`) now retries once and then keeps the text on screen, without replacing the status line with an error; (b) the "Scena simulata / Simulated scene" label on the canvas was cropped by `object-fit: cover`, now `contain`; (c) at 200% zoom the Settings button overflowed and the page scrolled sideways, now the top bar wraps; (d) "Dimmi cosa c'e'" while paused no longer resumes the spatial audio; (e) Tavoli sound moved from C2 (65-110 Hz) to G3 (196-330 Hz) following sound spec v2 | (a) error reported by the team; (b), (c), (d) found with an automated browser test at 390 px, 195 px (200% zoom) and 320 px width, not yet with real phones; (e) C reported that Tavoli was almost inaudible in headphones and on the phone speaker; to be re-listened by C |

## Test rounds

| Round | Who | Version | Date | Findings and changes made |
|---|---|---|---|---|
| UICI Rieti | Section vice-president (smartphone trial; number of people not recorded) | current at 2026-12-13 | 2026-12-13 | Assessment: "promising, with reservations" (prototype-stage technology). No change requested in writing. |
| R0 | Sighted people, blindfolded | to fill | to fill | to fill |
| R1 | Blind and low-vision people | to fill | to fill | to fill |

Add a row here after every session, then link each finding to the version that fixed it. Report numbers as measured, with the number of participants.

## How to add the next entry

One line per change, with the commit hash, the cause (a test, a person, a measurement, or "design") and a clear commit message such as `Fix: speech retry on synthesis-failed (Round 1, T3)`. Do not write a cause that was not observed.


Demo video: https://youtu.be/kZCLGeQCEus
