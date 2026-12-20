# PROJECT_STATE.md

## Done
- Assigned dedicated voice (`en-US-BrianMultilingualNeural`, `rate=+3%`, `pitch=-2Hz`) and electric-cyan instant `t=0.0` hook caption identity in `main.py`.
- Upgraded script prompt to 5–6 scenes / 75–95 words (28–36s target) with `<62`-word retry guard, closing comment question, and `_clean_cosmic_title`.
- Added topic + title token-overlap deduplication (`_is_duplicate_cosmic_item`, `_ensure_unique_title`) in `auto_pilot.py`.
- Focused Shorts to 1x/day US prime-time (`20:30 UTC`, 18h spacing in `uploader.py` & `daily_cosmic_shorts.yml`) and paused auto-cron on `weekly_long_cosmic.yml` (manual `workflow_dispatch` preserved while `0-view` long-form hurts retention); verified with `py_compile` + unit checks.

- (`2026-12-01`) Tightened script length guard to `64–88` words (`26–33s` sweet spot, fixing `44s` bloat) with `_cap_script_words(max_words=92)`, binary comment CTA, and routed fallback + `_ensure_unique_title` through expanded `_clean_cosmic_title`; verified with `py_compile` + unit tests.
- (`2026-12-05`) Moved `.github/workflows/daily_cosmic_shorts.yml` cron from `45 15 * * *` (`15:45 UTC`) to `17 8 * * *` (`08:17 UTC`) to absorb GitHub Actions cron lag ahead of the `20:30 UTC` publish slot.
- (`2026-12-09`) Integrated self-contained **HyperFrames + GSAP + Three.js** deterministic renderer (`hyperframes/cosmic_template.html`, `hyperframes/package.json`), wired `_render_with_hyperframes()` into `main.py` (with `RENDER_ENGINE=moviepy` fallback), and added Node.js 22 + `npm ci` to `.github/workflows/daily_cosmic_shorts.yml`.
- (`2026-12-09`) Upgraded `hyperframes/cosmic_template.html` to Finance-grade lit 3D wormhole tunnel (`28` metallic portal frames + dual scrolling `GridHelper` rails + `DEEP SPACE TELEMETRY` live SVG HUD panel) and verified `cosmic_v3_sample.mp4` (`27.50s`, `1080x1920 @ 30fps`, `h264 + aac`, `0` browser errors).

- (2026-12-12) Upgraded `hyperframes/cosmic_template.html` to **120 deterministic visual variants** (6 lit 3D scene architectures x 5 curated color palettes x 4 middle HUD panels, seeded by title hash) so consecutive daily uploads never look visually identical; verified 0 lint errors and 0 `PAGEERROR` via 1fps headless Chrome smoke render.

## Current State
- `youtube-shorts-cosmic-bot` upgraded with the lit 3D wormhole + live telemetry HUD template, verified locally, and pushed to `origin/main` (cron `08:17 UTC` -> publishes `20:30 UTC`).

## Next Step
- Monitor the next scheduled GitHub Actions `daily_cosmic_shorts.yml` run for SwiftShader render time and YouTube upload.

- (`2026-12-20`) Raised title truncation cap from 52 -> 90 chars in main.py to prevent mid-sentence title truncation.
