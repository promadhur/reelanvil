# Video Brief: How code renders a 15-second reel

## 1. Questionnaire Summary
- **Platform**: YouTube Shorts (cross-post to Reels / TikTok)
- **Goal**: Explain
- **Topic**: How code renders a 15-second reel — one JSON file, a paused GSAP timeline, headless Chromium + FFmpeg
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
- [ ] `npx hyperframes lint` passed — not yet run against a real HyperFrames install
- [ ] `npx hyperframes check` passed — not yet run against a real HyperFrames install
- [ ] Keyframe snapshots verified (`0.5s`, mid-point, end)

## 6. Render Log (Honest Demo Metrics)
- **Approved for Final Render**: No
- **Output Path**: `out/reel-final.mp4`
- **Actual Render Time**: Not rendered yet
- **Output Size & Duration**: Not rendered yet
- **Estimated Token / Compute Cost**: $0 local render + approx tokens used

## 7. Known Limitation
- The starter scenes hard-code the copy and colors from `data/reel.json` instead of loading the JSON at runtime. The values match exactly, but changing `data/reel.json` alone will not change the scenes — edit the matching scene file too. A JSON-driven loader is a planned follow-up, not in v0.1.
