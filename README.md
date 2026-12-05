# AI Cricket Performance Lab - vision demo

Static demo page showing the lab's vision pipeline on five real Creative Commons cricket batting clips from
Wikimedia Commons. **Simulation app, no machine connected.**

- `index.html` - the page (no external scripts, relative URLs only, so it works from a GitHub Pages sub-path).
- `assets/<clip>/annotated.mp4` - annotated video (H.264, yuv420p, faststart, 854x480).
- `assets/<clip>/contact_sheet.png` - 12 annotated frames.
- `assets/<clip>/metrics.json` - per-clip metrics; `assets/summary.json` - all clips.
- `LICENSE-NOTES.md` - licence and attribution for every clip (CC BY-SA; derivatives under the same licence).

Run date: 5 Dec 2026, 2-core cloud CPU. Detectors: classical OpenCV finder; trained detector
`frcnn-mnv3-fpn4-e2-2141301d3a3e` (smoke-test weights, trained on synthetic frames only); pose `mp-1.3.0/pose_landmarker_lite`.

Honest summary: the plumbing works and the low-confidence gate behaves, but ball detection on real footage does not work yet
(confident false positives on caps, shoes and crowd), and pose often follows the umpire or a fielder instead of the batter.
No line, length, speed or stride numbers are given - nothing is calibrated.

To publish: push this folder to a repository and enable GitHub Pages (any branch / folder). Open `index.html` locally
via a small web server (`python -m http.server`) so the videos stream.
