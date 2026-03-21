# Contributing

Thanks for helping improve this mod.

## Before you change anything

- Confirm you have the right to share any **images, video, or audio** you add. Fan projects should respect **Atlus / SEGA** and third-party asset terms.
- Keep edits focused: one logical change per pull request when possible.

## Project conventions

- **`manifest.json`** must stay valid JSON. Run a formatter or `python -m json.tool manifest.json` before committing.
- **Webmodding:** prefer **scoped** rules in the appropriate `webmodding/sites-*.css` file and add matching URL patterns in `manifest.json` instead of overly broad selectors on all sites.
- **Line endings:** repository uses LF for text files (see `.gitattributes`).

## Pull requests

- Describe what changed and why (sites affected, visual result).
- If you add new hosts to `matches`, mention them in the PR so reviewers can sanity-check scope.

## Issues

Use the templates under `.github/ISSUE_TEMPLATE/` when reporting bugs or requesting features.
