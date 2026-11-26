# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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
