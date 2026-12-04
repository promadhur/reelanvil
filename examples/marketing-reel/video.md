# Video Brief: ReelAnvil — Stop editing. Start forging. (marketing sample)

## 1. Questionnaire Summary
- **Niche**: Coding / developer tools — creators who make reels
- **Topic**: ReelAnvil itself: answer 11 questions, one JSON drives every scene, local render in seconds
- **Platform**: YouTube Shorts (cross-post to Reels / TikTok)
- **Goal**: Marketing / CTA — get viewers to github.com/promadhur/reelanvil
- **Dimension**: 2D
- **Duration / FPS**: 15s @ 30fps
- **Skill Level**: Intermediate
- **Voiceover**: No
- **Captions**: Yes
- **Assets**: Local Inter variable font, local GSAP
- **Token Budget**: Standard

## 2. Palette (engaging, high-contrast)
- Background: deep violet `#150826`; surface: violet `#2B115E`
- Text: white `#FFFFFF`; muted: light lavender `#D8B4FE`
- Accent: electric yellow `#FFD60A` (hook bar, labels, CTA); beat 2 label coral `#FF4D6D`; beat 3 label teal `#00E5A0`
- Why: yellow-on-violet is the highest-contrast warm/cool pair in the set, coral and teal give each beat its own colour so the eye tracks the 3 steps.

## 3. First 2 Seconds (Hook: 0.0s–2.0s)
- **Visual Action**: Yellow frame counter + progress bar sweep on frame 0
- **Hook Text**: "Stop editing. Start forging."
- **Subline**: "Reels in code. No timeline. No watermark."

## 4. Scene Plan
| Order | File | Time Window | Purpose |
| --- | --- | --- | --- |
| 1 | `data/reel.json` | 0.0–15.0s | Copy, palette, caption cues |
| 2 | `compositions/s01-hook.html` | 0.0–2.0s | Hook |
| 3 | `compositions/s02-core.html` | 2.0–11.5s | ASK / FORGE / RENDER beats |
| 4 | `compositions/s03-payoff.html` | 11.5–15.0s | CTA: github.com/promadhur/reelanvil |
| 5 | `compositions/captions.html` | 0.0–15.0s | Synced captions |

## 5. Mechanical Gates
- [x] `npx hyperframes lint` passed — 0 errors, 0 warnings
- [x] `npx hyperframes check` passed — 0 errors, 4 layout warnings (right/bottom edge, full-width element boxes; glyphs inside)
- [x] Keyframe snapshots verified (1s, 7s, 14s)

## 6. Render Log
- **Output Path**: `out/reel-final.mp4`
- **Actual Render Time**: 43.4s local render (HyperFrames 0.10.14)
- **Output Size & Duration**: 741 KB, 15.0s, 1080×1920, 30fps, H.264
- **Cost**: $0 local render
