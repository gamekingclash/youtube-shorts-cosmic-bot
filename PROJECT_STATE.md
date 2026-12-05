# PROJECT_STATE.md

## Done
- Assigned dedicated voice (`en-US-BrianMultilingualNeural`, `rate=+3%`, `pitch=-2Hz`) and electric-cyan instant `t=0.0` hook caption identity in `main.py`.
- Upgraded script prompt to 5–6 scenes / 75–95 words (28–36s target) with `<62`-word retry guard, closing comment question, and `_clean_cosmic_title`.
- Added topic + title token-overlap deduplication (`_is_duplicate_cosmic_item`, `_ensure_unique_title`) in `auto_pilot.py`.
- Focused Shorts to 1x/day US prime-time (`20:30 UTC`, 18h spacing in `uploader.py` & `daily_cosmic_shorts.yml`) and paused auto-cron on `weekly_long_cosmic.yml` (manual `workflow_dispatch` preserved while `0-view` long-form hurts retention); verified with `py_compile` + unit checks.

- (`2026-12-01`) Tightened script length guard to `64–88` words (`26–33s` sweet spot, fixing `44s` bloat) with `_cap_script_words(max_words=92)`, binary comment CTA, and routed fallback + `_ensure_unique_title` through expanded `_clean_cosmic_title`; verified with `py_compile` + unit tests.
- (`2026-12-05`) Moved `.github/workflows/daily_cosmic_shorts.yml` cron from `45 15 * * *` (`15:45 UTC`) to `17 8 * * *` (`08:17 UTC`) to absorb GitHub Actions cron lag ahead of the `20:30 UTC` publish slot.

## Current State
- `youtube-shorts-cosmic-bot` updated, verified, and pushed to `origin/main` (`13` subs, `9,150` views as of `2026-12-05`; cron `08:17 UTC` -> publishes `20:30 UTC`).

## Next Step
- Monitor 1x/day Cosmic Shorts (`20:30 UTC`) recovery over the next 5–7 days before re-enabling long-form cron.
