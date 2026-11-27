# Forgejo Graphite

A neutral graphite dark theme for [Forgejo](https://forgejo.org), inspired by
Linear's calm, low-noise interface. It ships as a single pure-CSS stylesheet
that inherits and re-tokens the stock `forgejo-dark` theme — nothing else.

Project home: <https://git.xximde.tech/xximde/ForgejoGraphite>

## Features

- **Neutral graphite palette** — a hue-neutral surface ladder (#131315 body,
  #17171A elevated surfaces, #212123 controls, #2B2B2F hairline borders) with
  a muted burnished-bronze accent (#B08D57) for links, active states, focus
  rings and primary actions, plus a restrained semantic set — bordeaux red,
  sage green, slate blue, amethyst violet, olive, ochre — used only where
  their meaning applies (status, danger, success, info). Neutral graphite
  dominates; no gradients, glow or decorative shadows.
- **Pure CSS** — one stylesheet that overrides design tokens on top of
  `theme-forgejo-dark.css`; no compiled or generated code.
- **No template overrides** — stock Forgejo templates stay untouched, so
  minor upstream updates do not conflict with the theme.
- **No additional JavaScript** — the theme does not ship or require scripts;
  the NoJS mode of the UI is styled by the same tokens.
- **No build tools** — the CSS is written by hand in plain browser-consumable
  syntax and ships ready to deploy.
- **Locally hosted IBM Plex fonts** — variable woff2 subsets of IBM Plex Sans
  (400–700) and IBM Plex Mono (400–600) for latin, latin-ext, cyrillic and
  cyrillic-ext, served from your own instance. No third-party font CDN.
- **Forgejo 17.0.2 compatibility** — developed and statically verified
  against Forgejo v17.0.0, re-verified against v17.0.2 (the update did
  not touch any frontend CSS/JS) and rendered live on a component harness
  built from v17.0.2 markup. No other version has been tested; no
  compatibility is claimed for untested releases.

## Screenshots

See the [`screenshots/`](screenshots/) directory. Screenshots are pending.

## Installation

See [INSTALL.md](INSTALL.md) for install, update and removal instructions.

Short version: copy `public/assets/` into your Forgejo custom directory,
append `graphite-dark` to `[ui] THEMES` in `app.ini`, restart Forgejo and
pick the theme in your profile settings.

## How it works

Forgejo loads `/css/index.css` followed by `/css/theme-<name>.css`, so a
theme file is always applied after the base styles. `theme-graphite-dark.css`
starts with `@import url("theme-forgejo-dark.css")` and then re-derives the
design tokens (steel surface ladder, primary ramp, semantic palette, console,
diff, badges) plus a component design system that aligns the Fomantic legacy
components with the modern Forgejo modules: unified radii, table/list
typography, dropdown item metrics, keyboard focus rings and checkbox/switch
refinements, plus accent states (nav pill, tab underline, topic chips).
The surface-state ladder is deliberately split — buttons, hover/active
states and inputs sit on separate rungs so hover feedback is visible.
Because most semantic tokens in the upstream dark theme
reference the steel ladder, overriding the ladder re-themes the whole UI
coherently.

The palette was checked with a WCAG contrast script; the main text/surface,
link, fill and status pairs meet AA (4.5:1). Only two intentionally dim or
conventional pairs fall below that threshold by design: dim console output
and the decorative ring on a primary-filled button. Two known areas keep
upstream's fixed colors because they are rendered client-side and are not
CSS-reachable: the contribution heatmap's green scale (set by the Vue
component) and the commit graph's categorical palette (set by the gitgraph
library).

## License

- Theme CSS: **GPL-3.0-or-later** — a derivative work of Forgejo's
  frontend CSS (GPL-3.0-or-later since Forgejo 9.0). See [LICENSE](LICENSE).
  Copyright (C) 2026 XXIMDE.
- IBM Plex Sans / IBM Plex Mono: **SIL Open Font License 1.1** — see
  [`public/assets/fonts/OFL-IBM-Plex-Sans.txt`](public/assets/fonts/OFL-IBM-Plex-Sans.txt)
  and [`public/assets/fonts/OFL-IBM-Plex-Mono.txt`](public/assets/fonts/OFL-IBM-Plex-Mono.txt).
