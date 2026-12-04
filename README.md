# ReelAnvil — Forge Reels in Code

Answer a few questions in Claude Code, Codex, Cursor, Copilot or Gemini — get the best stack, template, hook, build order and render steps for your reel. 2D, 3D and 4D. Local, deterministic, watermark-free.

Deterministic 2D, 3D, and 4D vertical video production in code. Local rendering with HyperFrames, Manim, Three.js, p5.js, Remotion, and Blender.

## What It Is

ReelAnvil is a code-first workflow and starter template for producing 7–34 second 9:16 reels (1080×1920). Instead of dragging keyframes in a GUI editor, you answer a short intake questionnaire, lock a persistent `video.md` brief, drive copy and timing from `data/reel.json`, and render locally to MP4 without watermarks.

HyperFrames (HTML + CSS + GSAP) is the default stack. Manim Community handles math scenes, Three.js or p5.js runs inside HyperFrames for 3D and 4D (3D over time), Remotion is the secondary React stack, and Blender is reserved for cases where photorealistic 3D is strictly required.

## Using `SKILL.md` with Your Agent

Drop `SKILL.md` into your project or agent skills directory:

- **Claude Code**: Place in `.claude/skills/reelanvil/SKILL.md` or reference it in your prompt.
- **Codex / Cursor / GitHub Copilot**: Keep `SKILL.md` at the repo root and reference `@SKILL.md` when starting a reel.
- **Gemini**: Attach `SKILL.md` or paste its contents at the start of a session.

The agent will first ask you for your niche and topic, then run the 12-question intake, recommend a stack and 2-second hook, write `video.md`, and wait for your approval before creating files or running commands.

## Styles — pick a look after seeing the preview

Open `styles/gallery.html` and watch the previews: **103 video styles** from [sunsiyuan/awesome-claude-video-styles](https://github.com/sunsiyuan/awesome-claude-video-styles) (CC BY 4.0, with attribution — videos and prompts belong to their creators). Click a style to copy its instruction, e.g. `Use ReelAnvil style: linear-style-launch-video`.

**12 styles have a ready ReelAnvil theme** (palette, typography, motion, layout in `styles/themes.json`): Linear, Kurzgesagt, Stripe Gradient, Manus, Terminal, 3Blue1Brown, Bar Chart Race, Neon Sign, Glitch Streetwear, Paper Storybook, Star Wars Crawl, Windows XP. Any other style can be built from its preview — the agent writes a custom theme in its own words, never copying the original prompt.

## Local Assets

GSAP is included in `assets/vendor/gsap.min.js`. The Inter variable font is not committed (binary file) — download `InterVariable.woff2` from the Inter releases and place it at `assets/fonts/inter-var.woff2` before rendering. The scenes fall back to system sans-serif without it.

## Quick Start (HyperFrames Local Render)

Requires Node 22+, Chromium, and FFmpeg on `PATH`.

```bash
# 1. Verify local environment (disable telemetry)
export HYPERFRAMES_NO_TELEMETRY=1
npx hyperframes doctor

# 2. Run mechanical gates before review
npx hyperframes lint
npx hyperframes check

# 3. Spot-check keyframes
npx hyperframes snapshot --at 0.5
npx hyperframes snapshot --at 7.5
npx hyperframes snapshot --at 14.5

# 4. Preview in browser
npx hyperframes preview

# 5. Single final local render (after sign-off)
npx hyperframes render -c ./index.html -o ./out/reel-final.mp4
```

## File Layout

```
reelanvil/
├── SKILL.md              # Agent workflow, questionnaire, stack table, guardrails
├── video.md              # Persistent project brief and render log
├── index.html            # 1080x1920 root composition mounting scene files
├── hyperframes.json      # Local project config (fps, dimensions, paths)
├── data/
│   └── reel.json         # Copy, palette, timings, caption cues
├── compositions/         # One file per scene (<=150 lines each)
│   ├── s01-hook.html
│   ├── s02-core.html
│   ├── s03-payoff.html
│   └── captions.html
├── assets/               # Local fonts (.woff2), vendor libs, media, audio
└── out/
    └── reel-final.mp4    # Final local render output
```

## Licences

Verify engine, font, and media licences before commercial or client delivery:

- HyperFrames: Apache 2.0 (free local rendering; paid credits apply only to optional hosted cloud/Studio)
- Manim Community: MIT
- Three.js: MIT
- p5.js: LGPL-2.1
- Remotion: Free for individuals and small teams; requires a Remotion Company License for commercial teams above its threshold
- Blender: GPL (rendered outputs belong to you; verify third-party 3D asset licences)

## Safety

- Read-only by default: Plans are presented in video.md before any file is written or command is executed.
- No auto-publish: Output stops at a local .mp4. No social platform APIs or upload scripts are included.
- Explicit approval: Destructive commands, package installs, and network requests require human confirmation.

If ReelAnvil helped with your video, a star on GitHub helps others find it: https://github.com/promadhur/reelanvil
