# Site — Design Standup

Static pages, no build step, no JavaScript, no external requests.
Served by GitHub Pages (`main`, `/docs`) and by Vercel at designstandup.app.

- `index.html`, `privacy.html` — the two pages (`privacy.html` mirrors `../PRIVACY.md`)
- `assets/ds/` — tokens, components, fonts and Phosphor icons copied from the
  DesignSystem package, with their licences
- `assets/site.css` — page layout
- `assets/img/` — icon and screenshots. Images are cached for a year: give a
  changed image a new file name
- `appcast.json` — what version 1.0 reads to find updates
- `DesignStandupBot-AppleSilicon.dmg`, `DesignStandupBot-Intel.dmg` — downloads;
  their SHA-256 values are in `appcast.json`
