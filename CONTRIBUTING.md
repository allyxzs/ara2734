# Contributing to ARA 2734 — Habitat Guardian · Primates

Thank you for helping improve this local-first, trilingual (EN/PT/ES) wildlife agent for primate habitat guardians.

## Ground rules
- **Local-first:** the app must work by opening `index.html` with no server, account, or network. Do not add trackers, remote fonts, or cloud dependencies; patrol records belong on the guardian's device.
- **i18n parity:** every user-facing string must exist in English, Portuguese (pt-BR), and Spanish. Update all three languages, the three READMEs, and `docs/guide.md` where relevant.
- **Guardian safety and ethics:** content must promote safe-distance reporting, no confrontation with armed people, community partnership, and generalized sensitive locations.

## Development
1. Clone the repository and open `index.html` in a browser.
2. Make focused changes; keep commits small and descriptive.
3. Run the test suite before submitting:

```bash
node tests/run.mjs
```

All checks must pass. CI runs the same command on every push and pull request.

## Pull requests
- Describe what changed and why, in any of EN/PT/ES.
- Mention how you verified patrol flows and language switching.
- Update `CHANGELOG.md` for user-visible changes.

## Reporting issues
Include browser, language, steps to reproduce, and patrol type involved. Never post precise locations of sensitive primate groups or patrol routes.
