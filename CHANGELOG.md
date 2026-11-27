# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.0] - 2026-11-27

### Added

- Visual redesign (P3) of the whole interface: a neutral graphite palette
  with a muted multi-accent set, verified live on a component harness built
  from real Forgejo v17.0.2 markup and bundled stylesheets (navbar, repo
  header, tabs, file tree, latest-commit row, README, code view, components,
  commits, pull request with diff, releases, settings, profile, footer).
- Muted accent palette mapped by semantics: burnished bronze for links,
  active states, focus rings and primary actions; bordeaux for red/danger;
  sage for green/success; slate for blue/info; amethyst for violet/purple;
  olive, ochre and dusty rose for the remaining Fomantic color roles.
  Neutral graphite stays dominant — no rainbow mosaic.
- Repository header composition (CSS geometry on parent containers only):
  16 px between the global navbar and the title row, vertically centered
  title and action buttons, 18 px repository title, 12 px between the title
  row and the navigation tabs, even 8 px gaps between the RSS / Watch /
  Star / Fork button groups; the buttons themselves keep stock compact
  metrics and the stock flex-wrap behavior on narrow screens.
- Component work in the P3 pass: rounded navbar items, notification counter
  recolored for contrast on the primary fill, and a rounded code-view
  container.

### Changed

- Surface ladder retuned to hue-neutral graphite: nav `#0D0D0F`, body
  `#131315`, boxes/code `#17171A`, controls `#212123`, hover/active
  `#262629` — deeper navigation, lighter working surfaces, no blue cast and
  no near-black walls.
- Primary ramp re-derived from bronze `#B08D57` with dark contrast text on
  solid fills (`#141416`, ~6:1); links use the lighter `#C6A983` tint
  (8.3:1 on body) and brighten one step on hover; selection retinted to
  `#B08D5766`.
- Button hover is now visible: the surface-state ladder was split so buttons
  (`--color-button`, `#212123`), hover/active (`--color-hover`/`--color-active`,
  `#262629`) and inputs stop sharing one token rung.
- Borders softened: hairlines `--color-secondary` `#2B2B2F` and floating
  surfaces (`--color-light-border` `#FFFFFF1C`); decorative shadows stay off.
- Semantic fills (red/orange/yellow/green/teal/blue/violet/purple/pink/
  brown) re-toned to muted values that pass AA with white text; badge text
  colors (red `#CB6F7B`, green `#7E9970`, yellow `#A98B2D`, orange
  `#C77E4F`) verified ≥ 4.5:1 on their tinted backgrounds.
- Diff, error/success/warning/info and oklch-derived colors aligned to the
  bordeaux/slate/sage families; oklch background chroma reduced to near
  zero so derived surfaces carry no hue cast.
- Chroma/CodeMirror palettes re-derived from the muted accent families
  (keywords amethyst, strings sage, functions slate, numbers ochre, types
  rose; comments kept at `#82828E`, 4.71:1 on the code background).

## [1.1.0] - 2026-11-27

### Added

- Component design system on top of the palette: unified radii across the
  Fomantic legacy components (menus, tables, segments, attached stacks,
  action inputs, tabular tabs, dropdown submenus — including the corners
  Fomantic declares with `!important`), keyboard focus rings for buttons,
  inputs, selection dropdowns and toggle switches (Fomantic removes button
  outlines), medium-weight table headers, semibold dialog titles, unified
  dropdown item metrics (34 px items, 0.75rem inline padding), and crisper
  checkbox corners with a flat toggle knob.

### Changed

- Syntax-highlighting comments (Chroma `c/c1/ch/cm/go/w` and CodeMirror
  `cm-comment`) raised from `#6E6E78` to `#82828E` to meet WCAG AA (4.5:1)
  on both code backgrounds.
- Verified against Forgejo v17.0.2: the v17.0.0 → v17.0.2 update changed no
  frontend CSS or JS; the theme's static verification passes unchanged
  against the v17.0.2 checkout.

## [1.0.0] - 2026-11-27

### Added

- `graphite-dark` theme (`theme-graphite-dark.css`): neutral graphite dark
  palette with an indigo accent for Forgejo 17.0.0, inheriting the stock
  `forgejo-dark` theme.
- Token override set: graphite steel surface ladder, indigo primary ramp,
  semantic palette (red/orange/…/brown with light and dark variants),
  console and ANSI colors, diff colors, error/success/warning/info message
  colors, badges, selection, tooltip and indicator colors, oklch parameters.
- Component adjustments: thin neutral scrollbars, hairline borders instead
  of decorative shadows (dialog, dropdowns, tippy, toasts), 6/8 px corner
  radii, link contrast fix, neutralized focus glow in the code editor.
- Cohesive Chroma and CodeMirror syntax highlighting palettes.
- Locally hosted variable woff2 subsets of IBM Plex Sans (400–700) and
  IBM Plex Mono (400–600) for latin, latin-ext, cyrillic and cyrillic-ext,
  with their SIL OFL 1.1 license files.
- Documentation: README, installation guide, this changelog.
