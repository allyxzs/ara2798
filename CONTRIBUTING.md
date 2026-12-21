# Contributing to ARA 2798 — Fauna Guide

Thanks for helping improve this local-first, trilingual (EN/PT/ES) frog and toad identification guide.

## Principles
- **Local-first:** the page must work offline from `index.html`; no trackers, no uploads, no account. User notes stay on the device.
- **i18n parity:** every user-facing string exists in English, Portuguese and Spanish with the same meaning. Never add a fact, species card or quiz question in only one language.
- **Honest identification:** prefer "unidentified" over a guess. Identification content must use at least three independent traits (skin, head, call, habitat, season, life stage) and warn that colour alone is unreliable.
- **Animal welfare:** content must never encourage handling, collecting or moving frogs/toads, or revealing exact locations of rare species.

## Layout
- `index.html` — the agent page (species, facts, quiz, EN/PT/ES).
- `docs/guide.md` — detailed trilingual usage guide; `docs/banner.svg` — banner.
- `examples/scenarios.md` — worked identification scenarios with PT/ES summaries.
- `tests/run.mjs` — automated checks. `.github/workflows/ci.yml` runs them on Node 20; `pages.yml` deploys GitHub Pages.

## Before you commit
1. Run the tests: `node tests/run.mjs` — all checks must pass.
2. Open `index.html` locally and switch EN → PT → ES, checking parity and layout.
3. If you touched docs, keep `docs/guide.md` trilingual and `examples/scenarios.md` summaries in PT and ES.
4. Keep commits small and descriptive (one logical change per commit).

## Content changes
- Species/fact/quiz edits: update all three languages in the same commit and keep counts consistent with `tests/run.mjs`.
- New identification traits: cite the trait type (visual, acoustic, habitat) and note look-alike risks.
- Translations: natural field-guide language, not word-for-word; scientific names stay unchanged.

## Reporting issues
Include language, browser, what you expected, what happened, and — for identification disputes — the traits and evidence (photo/call description, habitat, season), never an exact sensitive location.
