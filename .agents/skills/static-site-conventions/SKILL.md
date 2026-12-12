---
name: static-site-conventions
description: Edit HTML, CSS, SVG animations, and canvas scripts in harjoulabs-site/public/ or run site lint checks. Use when modifying static site pages or assets. Do not use for wrangler.jsonc edits, deployment changes, or Bucket 3 documentation passes.
---

# Static Site Conventions

This skill defines styling, animation, asset, and verification rules for
`harjoulabs-site/public/`.

## Zero-Build Architecture

- Serve all HTML, CSS, and inline JavaScript directly from `public/`.
- Do not add a bundler, build step, or `node_modules/` directory.
- Keep `wrangler.jsonc` unmodified during site work.

## Styling and Typography

- Load Tailwind CSS via CDN (`https://cdn.tailwindcss.com`) with the inline
  `tailwind.config` block (`darkMode: 'class'`).
- Keep the font stack: `sans` (`Inter`), `mono` (`JetBrains Mono`), and `pixel`
  (`Silkscreen`).
- Preserve the dark surface palette (`#0b111b` background, `#e2e8f0` text,
  `.studio-card`, `.astro-stage`).

## Root-Relative Asset Paths

Use root-relative URLs on both `/` and `/privacy/` so nested routes resolve
cleanly:

- `/favicon.ico`
- `/favicon.svg`
- `/favicon-32x32.png`
- `/favicon-16x16.png`
- `/apple-touch-icon.png`

## Flask SVG Animation (`#harjou-logo`)

- `playBootThenIdle()` switches `#harjou-logo` from `.anim-boot` to
  `.anim-idle` after `3250ms`.
- `.anim-idle` runs 12-FPS stepped spark loops (`steps(18, end)` and
  `steps(24, end)`).
- `#logoReplayBtn` replays `playBootThenIdle()` on click.
- Preserve `@media (prefers-reduced-motion: reduce)` disabling
  `#harjou-logo *` animations.

## Astrocurve Canvas (`#astroCanvas`)

- Cap `devicePixelRatio` (`dpr`) at `2` when sizing `#astroCanvas`.
- Maintain 42 background stars and update canvas dimensions on window `resize`.
- Trigger `radiusBoost` and `angularBoost` pulses and update `#pulseReadout`
  text.

## Verification Gates

Run all checks from `harjoulabs-site/`:

- HTML lint: `mise exec -- superhtml check public/`

- Offline link check:

  ```bash
  mise exec -- lychee --offline --no-progress --format compact \
    --include-fragments --root-dir public public/
  ```

- Spell check: `mise exec -- typos --format brief --color never public/`

- Pre-commit suite: `mise exec -- lefthook run pre-commit`
