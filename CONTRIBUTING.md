# Contributing to ARA 2960 — Host · Neighborhood

Thanks for helping the Host welcome people better. ARA 2960 is a local-first, trilingual (EN/PT/ES) home and everyday agent that runs as a single static page.

## Principles
- **Local-first:** no accounts, no servers, no tracking. User data stays in the browser (local storage) and must never be sent anywhere.
- **Trilingual parity (i18n):** every user-visible string must exist in English, Portuguese (pt-BR) and Spanish (es) with the same meaning and tone. When you add or change a string, update all three languages in the same commit, and mirror changes in `README.md`, `README.pt-BR.md` and `README.es.md`.
- **Static and dependency-free:** `index.html` must work opened directly from disk and on GitHub Pages. Do not add build steps or external requests.

## Before you commit
Run the test suite:

```sh
node tests/run.mjs
```

All checks must pass. The same command runs in CI (`.github/workflows/ci.yml`) on every push and pull request.

## Making changes
1. Keep commits small and focused, with clear messages (e.g. "Add guest allergy checklist").
2. Test the page in all three languages and at mobile width.
3. Update `docs/guide.md` and `examples/scenarios.md` when behavior changes.
4. Add a line to `CHANGELOG.md` under "Unreleased".

## Reporting issues
Describe the language, browser, what you expected and what happened. Screenshots help; personal guest data does not — please anonymize it.
