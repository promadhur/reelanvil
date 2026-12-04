# Video Brief: How code renders a 15-second reel

## 1. Questionnaire Summary
- **Niche**: Coding / developer tools
- **Topic**: How code renders a 15-second reel — one JSON file, a paused GSAP timeline, headless Chromium + FFmpeg
- **Platform**: YouTube Shorts (cross-post to Reels / TikTok)
- **Goal**: Explain
- **Dimension**: 2D
- **Duration / FPS**: 15s @ 30fps (valid range: 7–34s)
- **Skill Level**: Intermediate
- **Voiceover**: No
- **Captions**: Yes
- **Assets**: Local Inter variable font, local GSAP
- **Token Budget**: Standard

## 2. Stack & Licence Check
- **Selected Stack**: HyperFrames
- **Template**: hf-9x16-starter
- **Commercial / Paid Work?**: No
- **Licence Verification**:
  - Engine: HyperFrames Apache 2.0
  - Fonts: Inter OFL — assets/fonts/
  - Audio/Media: None

## 3. First 2 Seconds (Hook: 0.0s–2.0s)
- **Visual Action**: Immediate motion on frame 0 — no static first frame
- **Hook Text (<=7 words)**: "450 frames. Zero timelines dragged."
- **Audio / Beat**: None

## 4. Scene Plan & Build Order
| Order | File | Time Window | Purpose | Line Cap | Status |
| --- | --- | --- | --- | --- | --- |
| 1 | `data/reel.json` | 0.0–15.0s | Copy, palette, caption cues | <=100 | [x] |
| 2 | `compositions/s01-hook.html` | 0.0–2.0s | Visual hook + headline | <=150 | [x] |
| 3 | `compositions/s02-core.html` | 2.0–11.5s | Core 2D visual | <=150 | [x] |
| 4 | `compositions/s03-payoff.html` | 11.5–15.0s | Takeaway / CTA / loop | <=150 | [x] |
| 5 | `compositions/captions.html` | 0.0–15.0s | Synced caption overlay | <=150 | [x] |

## 5. Mechanical Gates (Before Review)
- [x] All scene files <=150 lines
- [x] No external network fetches, `Date.now()`, unseeded `Math.random()`, or `repeat: -1`
- [x] Text and captions inside 9:16 safe zones
- [x] `npx hyperframes lint` passed — 2026-12-04, HyperFrames 0.10.14: 0 errors, 4 warnings (composition divs in index.html lack stable ids for Studio editing)
- [x] `npx hyperframes check` passed — 2026-12-04, HyperFrames 0.10.14: 0 errors; 11 layout warnings (text near TikTok/Reels/Shorts safe-zone edges) + 1 craft warning (subline on screen 1.5s, under its 2.6s floor); 19/19 contrast checks pass WCAG AA; no audio
- [x] Keyframe snapshots verified (`1s`, `7s`, `14s`) — frames checked visually, text/captions readable

## 6. Render Log (Honest Demo Metrics)
- **Approved for Final Render**: Yes (demo render)
- **Output Path**: `out/reel-final.mp4`
- **Actual Render Time**: 41.5s local render (HyperFrames 0.10.14, headless Chrome + FFmpeg, 450 frames)
- **Output Size & Duration**: 701 KB, 15.0s, 1080×1920, 30fps, H.264
- **Estimated Token / Compute Cost**: $0 local render + approx tokens used
- **Render notes**: needed `browser ensure` (Chrome Headless Shell download) and `chmod go-w ~ ~/.cache` for HyperFrames' cache-permission check.
- **v0.1.1 safe-zone fix (2026-12-04)**: scene padding widened to 280px top / 200px sides / 480px bottom, captions lifted to 600px bottom, headline/beat/caption fonts shrunk. `lint` now 0 errors / 0 warnings (clip divs got stable ids); `check` still passes with 6 layout warnings (down from 11) — all right/bottom edge, on full-width block elements whose boxes span the content width while the glyphs sit well inside. Pushing narrower (320px sides / 700px caption bottom) was tried and reverted: it made `check` fail with 4 overlap/occlusion errors because captions collided with the centred scene text. Do not go narrower than 200px sides / 600px caption bottom without re-testing overlap.

## 7. Known Limitation
- The starter scenes hard-code the copy and colors from `data/reel.json` instead of loading the JSON at runtime. The values match exactly, but changing `data/reel.json` alone will not change the scenes — edit the matching scene file too. A JSON-driven loader is a planned follow-up, not in v0.1.
