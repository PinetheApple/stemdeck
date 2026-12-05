# Contributing to StemDeck

This is a fork of StemDeck. Contributions of all kinds are welcome, whether you write code or not.

By participating you agree to follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Ways to contribute

- **Report a bug:** open an [issue](https://github.com/PinetheApple/stemdeck/issues/new/choose). Include your OS, how you run StemDeck (`run.sh`, Docker), the version shown under **About** in the top bar, and clear steps to reproduce.
- **Suggest a feature:** open an [issue](https://github.com/PinetheApple/stemdeck/issues/new/choose) that describes the problem you want solved.
- **Improve the docs:** fixes and clarifications to the README or the pages in `docs/` are always useful.
- **Write code:** bug fixes and features, as a pull request against `main`. For anything larger than a small fix, open an issue first so the approach is agreed before you invest time.
- **Found a security issue?** Do not open a public issue; see [SECURITY.md](SECURITY.md).

## Project layout

- `app/`: the FastAPI backend: HTTP API (`app/api/`), audio pipeline (`app/pipeline/`), job registry and settings (`app/core/`).
- `static/`: the web UI: plain ES-module JavaScript, HTML and CSS, with no build step. `static/mobile/` is the phone UI.
- `desktop/`: the Tauri v2 desktop shell (Rust) that wraps the backend and UI.
- `build/`: the Dockerfile and Compose file.
- `scripts/`, `packaging/`: desktop packaging scripts.
- `tests/`: pytest for the backend, `tests/js/` node tests, `tests/e2e/` Playwright browser tests.

## Development setup

You need [uv](https://docs.astral.sh/uv/), Python 3.12 and `ffmpeg` on your PATH.

```bash
uv sync --python 3.12 --all-extras   # the Python environment, with ruff and pytest
./run.sh start                       # the backend at http://localhost:8000, https on :8444
./run.sh restart                     # after backend changes
./run.sh stop
```

Frontend changes are picked up on reload.

## Before you open a pull request

The fork has no CI: GitHub Actions is off, and the workflow files in `.github/` do not run. A pull request is merged after review and after the checks for what it changes pass locally. Run the checks that cover your change, and say in the pull request which ones you ran:

```bash
uv run ruff check app/ tests/
uv run ruff format --check app/ tests/
uv run pytest tests/test_<area>.py -q          # backend tests for the code you changed
node --check static/js/<changed>.js            # syntax of any JS you touched
node tests/js/<name>.test.mjs                  # node tests for the module you changed
npx playwright test tests/e2e/<name>.spec.mjs  # browser tests for the UI you changed
```

Browser tests need `npm ci` and `npx playwright install chromium` once. For Rust changes in `desktop/`, also run `cargo fmt --check` and `cargo clippy -- -D warnings`.

New API endpoints and pipeline stages come with tests under `tests/`; see the existing `tests/test_*.py` files for patterns.

## Commits and pull requests

- Branch off `main` and open the pull request against `main` of this fork.
- Use [Conventional Commits](https://www.conventionalcommits.org/) for commit messages and pull request titles (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`).
- Keep each pull request focused, and describe what changed, why, and how you tested it.
- Changes from the original project are not merged wholesale: each upstream fix worth having is opened as an issue here and ported on its own.

## License

StemDeck is licensed under the [GNU Affero General Public License v3.0 only](LICENSE) (AGPL-3.0-only). Contributions are accepted under the same license: by contributing, you agree that your contributions are licensed under AGPL-3.0-only.
