# Ann Takamaki - Shibuya Station (Opera GX mod)

Persona 5-inspired **Opera GX** mod: animated wallpaper, crimson / light-pink theme, and scoped webmodding for major sites.

**Mod version:** see `manifest.json` → `version` (currently **1.2.0**).

## Features

- **Wallpaper:** video background + `first_frame` poster (`wallpaper/`)
- **Theme:** dark / light HSL accents (`payload.theme`)
- **Webmodding:** global atmosphere + per-site CSS bundles (`webmodding/`, URL-scoped in `manifest.json`)

## Requirements

- [Opera GX](https://www.opera.com/gx) with mod support enabled

## Install (local mod folder)

1. Clone or download this repository.
2. In Opera GX, open the mods / GX corner area and choose the option to **load a mod from a folder** (wording varies by version).
3. Select the folder that contains **`manifest.json`** (repository root).

If the mod fails to load, use Opera’s error message (often invalid JSON or a missing file path in the manifest).

## Repository layout

| Path | Purpose |
|------|--------|
| `manifest.json` | Mod definition (schema 1, `manifest_version` 3) |
| `license.txt` | Text shipped inside the mod payload |
| `icon_512.png` | Store-style icon |
| `wallpaper/` | Video + first-frame image |
| `webmodding/ann-takamaki.css` | Global styles (all URLs) |
| `webmodding/sites-*.css` | Site bundles (matched origins only) |
| `.github/` | Issue templates, PR template, CI workflow |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## Legal / credits

- **Persona** and related marks are trademarks of **Atlus** / **SEGA**. This is a **fan project** and is not affiliated with or endorsed by Atlus or SEGA.
- Wallpaper source is credited in `license.txt`. Replace or re-encode assets if you publish elsewhere and need different licensing.
- Repository **LICENSE** applies to this repo’s text/CSS/config. **Fan-created artwork and third-party wallpaper** may be subject to separate terms; you are responsible for compliance when redistributing.

## Security

See [SECURITY.md](SECURITY.md).
