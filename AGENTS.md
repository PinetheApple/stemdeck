# StemDeck (fork)

A local stem-separation and practice app: a FastAPI backend separates songs with Demucs and serves a plain-JS studio. This repository is the PinetheApple/stemdeck fork of stemdeckapp/stemdeck; work targets the fork.

## Layout

- `app/api/` HTTP routes (all under `/api`, mounted in `app/api/router.py`), `app/pipeline/` separation and analysis, `app/core/` config, settings, registry, files on disk.
- `static/` desktop UI: ES modules loaded straight by the browser, no bundler and no build step. `static/mobile/` is the phone UI; `/` serves it by user agent, and `/?ui=mobile` or `/?ui=desktop` forces either.
- `tests/` pytest, `tests/js/*.test.mjs` plain node tests, `tests/e2e/*.spec.mjs` Playwright against a real backend, `tests/acceptance/` a Windows release-build run (not part of normal work).
- `desktop/` Tauri v2 shell (Rust). `build/` Dockerfile and Compose file.

## Commands

```bash
uv sync --python 3.12 --all-extras      # Python env; --all-extras brings ruff and pytest
./run.sh start | restart | stop | status # server on :8000, https on :8444; log in .run/uvicorn.log
uv run ruff check app/ tests/ && uv run ruff format --check app/ tests/
uv run pytest tests/test_<area>.py -q
node --check static/js/<file>.js
node tests/js/<name>.test.mjs
npm ci && npx playwright install chromium   # once, for browser tests (package-lock.json: npm)
npx playwright test tests/e2e/<name>.spec.mjs
```

Tests are targeted: run the tests for what the change adds or touches, not the whole suite.

## Conventions

- Conventional Commits for commits and PR titles; one focused PR per change, against `main` of the fork.
- No CI runs (Actions is off; `.github/workflows` is inherited and inert). The PR body states which local checks ran.
- `gh` resolves to upstream from this checkout, so pass `-R PinetheApple/stemdeck` on every `gh` call.
- Upstream fixes arrive as fork issues and are ported one by one; upstream `main` is never merged in.
- Every user-visible string is a key in `static/js/i18n.js`, added for all 11 languages. A missing key falls back to English silently, so nothing fails when one is forgotten.

## Gotchas

- The version comes from git tags (hatch-vcs). A shallow or tagless clone needs `SETUPTOOLS_SCM_PRETEND_VERSION=0.0.0`.
- `uv sync` restores the locked torch wheels. On an RTX 50 series card, `./run.sh start` swaps the CUDA 12.8 build back in; a bare `uv run uvicorn` does not.
- Browser tests start `tests/e2e/serve.sh` on port 8123 with a throwaway seeded jobs dir, one worker. Locally Playwright reuses a server already on 8123, so stop a stale one first.
- Job ids are 12 lowercase hex characters (`JOB_ID_RE` in `app/core/config.py`); fixtures with other ids are 404s.
- The page runs under a strict Content-Security-Policy (`_CSP` in `app/main.py`). A new outside origin the page fetches needs a CSP entry, checked by `tests/test_csp.py`.
- `docs/song-bundle.md` defines the format `app/api/bundle.py` writes; change both together. Endpoints in `docs/api.md` and `docs/takes.md` follow the routes.
- `app/_vendor/` is a verbatim third-party payload, excluded from ruff; refresh it with `scripts/update_vendored_ejs.py`, never by hand.
