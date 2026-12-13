# Changelog

Each entry says **what** changed and **why**. Version numbers group the commits of each day; check them against the git history. The "Why" column names the test or observation behind the change. Entries marked *design* come from the team's own reasoning, not from a user test.

| Version | Date | What changed | Why | Result in the next test |
|---|---|---|---|---|
| 0.2 | 2026-12-06 | First page: camera and audio unlock | Check that audio starts on a tap (iOS needs a gesture) | Audio errors now logged (design) |
| 0.4 to 0.8 | 2026-12-08 | Object detection, tracking, 8 sound groups, spoken names | Core idea (design) | n/a |
| 1.0 | 2026-12-08 | High-contrast UI, 3-voice cap with hysteresis, "Dimmi cosa c'e'" button, `?lab=1`, `?debug=1` | Too many simultaneous sounds are tiring; blind users need a way to ask for words (design) | To be measured in Round 1 |
| 1.1 | 2026-12-08 | No-camera demo scene (40 s) | Judges and testers can try the app without a camera (design) | n/a |
| 1.2 | 2026-12-08 | Italian/English interface and speech | Testers and judges use both languages (design) | n/a |
| 1.3 | 2026-12-08 | Fix: truncated script made buttons unclickable | The page loaded but the controls did not respond (pull request #1) | Fixed |
| 1.4 | 2026-12-11 | Inference at 320x240, adaptive polling, pause when tab hidden, timing in `?debug=1` | Phone heat and delay (design, to confirm on devices) | To be measured |
| 1.5 | 2026-12-12 | Fix: `?debug=1` panel covered the Start and Demo buttons | Found in an automated browser test: the overlay intercepted taps | Fixed |

## Test rounds

| Round | Who | Version | Date | Findings and changes made |
|---|---|---|---|---|
| UICI Rieti | Section vice-president (smartphone trial; number of people not recorded) | current at 2026-12-13 | 2026-12-13 | Assessment: "promising, with reservations" (prototype-stage technology). No change requested in writing. |
| R0 | Sighted people, blindfolded | to fill | to fill | to fill |
| R1 | Blind and low-vision people | to fill | to fill | to fill |

Add a row here after every session, then link each finding to the version that fixed it. Report numbers as measured, with the number of participants.

Early snapshots are in [`archive/`](archive/).
