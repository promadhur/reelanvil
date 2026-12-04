# ReelAnvil Styles

Pick a look after seeing it move — then your agent builds your reel in that style.

## How to pick

1. Open `gallery.html` (or the Styles page) and watch the preview GIFs.
2. Filter by category or search — e.g. `linear`, `kurzgesagt`, `neon`, `glitch`.
3. Click a style. Copy the line it gives you, e.g. `Use ReelAnvil style: linear-style-launch-video (Linear Style Launch)`, and paste it to your agent with your niche and topic.
4. The agent applies the style's palette, typography, motion and layout from `themes.json` (for the 12 ready themes) or builds a custom theme from the preview + description for any other style.

## Files

- `styles.json` — all **103 styles** from [sunsiyuan/awesome-claude-video-styles](https://github.com/sunsiyuan/awesome-claude-video-styles): id, name, category, description, preview GIF URL, original template URL, sample credit.
- `themes.json` — **12 curated themes** with full ReelAnvil specs (palette, typography, motion, layout, stack) written for this repo:
  1. `linear-style-launch-video` — Linear Style Launch
  2. `kurzgesagt-style-what-if` — Kurzgesagt Style Explainer
  3. `stripe-style-gradient-launch` — Stripe Style Gradient Launch
  4. `manus-style-launch-video` — Manus Style Launch
  5. `claude-code-style-terminal-launch` — Terminal Launch
  6. `3blue1brown-style-math-explainer` — 3Blue1Brown Style Math Explainer
  7. `bar-chart-race` — Bar Chart Race
  8. `neon-shop-sign` — Hong Kong Neon Sign
  9. `glitch-streetwear-drop` — Glitch Streetwear Drop
  10. `paper-storybook-intro` — Paper Cut Storybook Intro
  11. `star-wars-style-opening-crawl` — Star Wars Style Opening Crawl
  12. `windows-xp-style-error-meme` — Windows XP Style Error Meme
- `gallery.html` — the picker page. Loads `styles.json` + `themes.json`, shows every preview, lets you filter/search and copy the style instruction.

## Attribution — read this

Source list: [sunsiyuan/awesome-claude-video-styles](https://github.com/sunsiyuan/awesome-claude-video-styles), shared under **CC BY 4.0**. The list and its organisation are CC BY 4.0; **every video and prompt belongs to its creator**.

What ReelAnvil does:
- Lists the styles with attribution, and links to the original preview GIFs and template pages (it does not re-host the GIFs or copy the prompts).
- Writes its own theme specs (palettes, motion, layout) for the 12 curated styles, in its own words.
- Renders everything locally in code.

What it does **not** do: copy the original long prompts, claim the sample videos as its own, or claim any affiliation with the brands whose looks the style names describe (Linear, Kurzgesagt, Star Wars, Windows XP, Apple, Stripe, etc.). Those names describe a look to be inspired by — the same way the source list uses them.
