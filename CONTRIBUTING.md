# Contributing to ADAXAI MVP

ADAXAI is an MVP in development. It is not a medical device, is not clinically validated and is not
production-ready (see [README: Known limitations](README.md#known-limitations)). This guide covers
local setup, the checks to run before a pull request and the rules that keep the repository safe.

## Set up

Requirements: Node.js 22.12+ and npm, and Python 3.11+. No Docker and no PostgreSQL install are
needed; the PostgreSQL binaries come from the `embedded-postgres` npm package.

```bash
npm install
npm run setup     # creates .env with generated local passwords, starts PostgreSQL, migrates, seeds synthetic staff
npm run dev       # http://127.0.0.1:5173
```

The full details, the optional local speech and language models, and troubleshooting are in the
[README](README.md#quick-start). The scripts are verified on Windows 11 x64 only; see
[Checks on Linux](#checks-on-linux) for what is known to work elsewhere.

## Before you open a pull request

```bash
npm run typecheck      # TypeScript across all workspaces and the e2e tests
npm run lint           # oxlint (warnings fail) + ruff for both Python services
npm run test:web       # web unit tests (node --test)
npm run test:thermal   # pytest, thermal service
npm run test:speech    # pytest, speech service
npm run test:api       # vitest against the real test database (needs the local PostgreSQL from `npm run setup`)
npm run test:e2e       # Playwright (needs the local PostgreSQL and Playwright's Chromium)
```

`npm test` runs all the test commands in order. `npm run lint`, `test:thermal` and `test:speech`
need the Python virtual environments (`node scripts/thermal.mjs venv`, `node scripts/speech.mjs venv`;
`npm run setup` creates both).

### Continuous integration

`.github/workflows/ci.yml` runs on every push to `main` and every pull request. It runs only the
checks that need no database, no secrets and no model download: `npm ci`, typecheck, lint, the web
unit tests, the web production build, both Python test suites, and the API test files that do not
touch PostgreSQL. **The database-backed API tests and the Playwright suite are not run in CI**; run
them locally before a pull request that changes the API, the schema or a screen.

### Checks on Linux

The CI runner is Linux. Known differences from Windows:

- `services/llm/runtime.lock.json` pins a llama.cpp runtime for `win32-x64` only, so
  `scripts/llm.mjs` refuses to run on Linux. In `apps/api/test/llm-lock.test.ts` the three tests
  that read the launcher's `--dry-run` plan are therefore skipped on Linux (reported as skipped,
  with the reason in the suite name) and one test checks the refusal instead; the rest of the file
  runs, and CI runs it. On a pinned platform the three tests run and the refusal test is skipped.
- The thermal tests that need the sample images are skipped unless the samples have been fetched
  (`node scripts/fetch-thermal-samples.mjs`, part of `npm run setup`).
- `scripts/db.mjs` (embedded PostgreSQL) is not verified on Linux or macOS, and PostgreSQL refuses to
  run as the `root` user.

## Rules that protect patients and the project

- **Synthetic data only.** Never commit real patient data, real names with contact details, real
  hospital or registration identifiers, recordings or images of real people. Seed data, fixtures and
  evaluation sets must stay fictional and say so.
- **No secrets in the repository.** Passwords and keys live in `.env` (git-ignored); only
  `.env.example` with empty values is tracked. Do not commit `.data/`, `storage*/` or `backups/`.
- **Never edit an applied migration.** Migrations in `apps/api/drizzle/` are checksummed and
  additive; add a new one with `npm run db:generate`.
- **Honest documentation.** Say what is real, what is rule-based, what is a test double and what was
  never run. Do not claim clinical validation, regulatory compliance or measurements that were not made.
- **Decisions are recorded.** Significant design decisions get an ADR in [docs/adr/](docs/adr/), and
  [docs/STATUS.md](docs/STATUS.md) records what was built and what the tests showed.

## Commits and pull requests

- Keep each pull request to one change, and describe what was verified and how.
- State plainly anything that was not tested.

## AI-assisted development

Parts of this project are developed with [Claude Code](https://claude.com/claude-code). AI-assisted
commits carry a `Co-Authored-By: Claude` trailer, and all changes are reviewed by the maintainer
before they are merged.
