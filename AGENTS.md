# harjoulabs-site

Zero-build static website served from `public/`.

## Directory Map

| Path | Purpose |
| :--- | :--- |
| `public/index.html` | Primary landing page (`#harjou-logo`, `#logoReplayBtn`, `#astroCanvas`, `#pulseReadout`) |
| `public/privacy/index.html` | Privacy policy page |
| `public/favicon*`, `public/apple-touch-icon.png` | Root-relative site icons |
| `wrangler.jsonc` | Read-only deployment boundary; do not edit during site work |
| `.assetsignore` | Static asset upload exclusions |
| `.rgignore` | Hides Bucket 3 docs, lockfiles, and binary assets from search |
| `mise.toml` | Site linter and tool versions |
| `lefthook.yml` | Pre-commit and pre-push verification hooks |

## Sandbox-Safe Commands

- Build: None (zero-build static HTML in `public/`).

- HTML lint: `mise exec -- superhtml check public/`

- Offline link check:

  ```bash
  mise exec -- lychee --offline --no-progress --format compact \
    --include-fragments --root-dir public public/
  ```

- Spell check: `mise exec -- typos --format brief --color never public/`

- Pre-commit suite: `mise exec -- lefthook run pre-commit`

## Guardrails

- Keep `wrangler.jsonc` unmodified during routine coding tasks.
- Use root-relative asset paths for all pages under `public/`.

## Glossary

- **static site**: Client-rendered HTML, CSS, and JavaScript served from `public/`.
- **zero-build**: Source files in `public/` deploy directly without a bundler step.
- **root-relative path**: Asset URL starting with `/` so nested routes resolve cleanly.
- **deployment boundary**: Configuration file (`wrangler.jsonc`) locked to
  read-only during site edits.

## Skills

- [static-site-conventions](.agents/skills/static-site-conventions/SKILL.md):
  Tailwind CDN config, root-relative asset paths, `#harjou-logo` SVG timing,
  `#astroCanvas`, and lint gates.
