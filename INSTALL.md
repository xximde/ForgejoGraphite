# Installation

Requirements: Forgejo **17.0.2** — the newest version this theme has been
verified against (static checks on v17.0.0 and v17.0.2 — no frontend CSS/JS
changed between them — plus live rendering on a v17.0.2 component harness).
You need access to the Forgejo custom directory and
`app.ini` on the server.

The repository mirrors the Forgejo custom-directory layout, so installing
means copying `public/assets/` into your custom directory. No build step is
involved at any point.

## Install

1. Locate your custom directory (`CustomPath` in Site Administration →
   Configuration, or the `custom/` directory next to your Forgejo data).
   The examples below write `<custom>` for that path.

2. Copy the assets (create the target directories if they do not exist):

   ```sh
   cp -r public/assets/css   <custom>/public/assets/
   cp -r public/assets/fonts <custom>/public/assets/
   ```

   Keep the file names unchanged: Forgejo resolves a theme by looking up
   `theme-<name>.css`.

3. Register the theme in `app.ini` — append to the existing list, do not
   replace it (invalid names in the list reset users to the default theme):

   ```ini
   [ui]
   THEMES = <existing-list>,graphite-dark
   ```

4. Restart Forgejo. The `THEMES` list is read at startup only.

5. Enable the theme: Profile → Settings → Appearance → Theme →
   `graphite-dark`. To make it the default for new users, also set:

   ```ini
   [ui]
   DEFAULT_THEME = graphite-dark
   ```

## Verify

- `https://<your-instance>/assets/css/theme-graphite-dark.css` returns the
  stylesheet.
- `https://<your-instance>/assets/fonts/ibm-plex-sans-latin.woff2` returns
  a font file.
- In the browser console:
  `getComputedStyle(document.documentElement).getPropertyValue('--steel-800')`
  returns `#101012` (theme loaded and not reset by the server).
- After switching themes, hard-refresh (Ctrl+F5): stylesheets are cached by
  the browser.

## Update

1. Copy the new `public/assets/` files over the old ones — the theme is a
   single CSS file plus fonts.
2. No Forgejo restart is required for asset changes; do a hard refresh
   (Ctrl+F5) in the browser.

## Removal

1. In `app.ini`, remove `graphite-dark` from `[ui] THEMES`. Users who had
   selected it fall back to the instance default theme on next request.
2. Restart Forgejo.
3. Delete the theme file and fonts:

   ```sh
   rm <custom>/public/assets/css/theme-graphite-dark.css
   rm <custom>/public/assets/fonts/ibm-plex-*.woff2
   ```

   The `OFL-*.txt` license files can be removed together with the fonts.
