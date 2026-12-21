# Contributing to ARA 3037 — Imaginary Cartographer · Creatures

Local-first, trilingual (EN/PT/ES), single-page invented cartography: no account, server, tracking, or build.

## Ground rules
- **Local-first:** no network/analytics/accounts/external assets; state under `ara3037:` localStorage.
- **i18n parity:** all strings EN/PT/ES; update three READMEs together.
- **Honest limits:** maps are invented for stories/games, never real geography, navigation, or animal locations.
- **One file:** app `index.html`; docs `docs/`, examples `examples/`, tests `tests/`.

## Before commit
```bash
node tests/run.mjs
```
Checks files, parity, prefix, honest limits. CI same on push/PR.

## Changes
Try EN/PT/ES; small role-specific edits; new facts/quiz in 3 languages, searchable; update CHANGELOG/guide/scenarios when usage changes; re-run tests.

## Accessibility
Contrast, visible focus, keyboard controls; language switch keeps place/progress.
