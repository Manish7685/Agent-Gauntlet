# Development guide

Every command used to build, test and run the harness. Design and threat model:
`docs/design/SEC-1_design.md`; user guides: `docs/guides/`.

## Commands

If `uv` is not on your PATH, run it as `python -m uv`.

| Task | Command |
|---|---|
| Setup | `uv sync --locked` |
| Lint / format | `uv run ruff check .` · `uv run ruff format .` |
| Types | `uv run mypy` |
| All tests + coverage | `uv run pytest --cov` |
| One test | `uv run pytest tests/test_config.py::test_unknown_key_is_rejected` |
| Smoke only | `uv run pytest -m smoke` |
| Pre-commit | `uv run pre-commit run --all-files` |
| Recheck design simulation (about 1 min) | `uv run python -m simulations.primary_test --check` |
| Build | `uv build` |
| CLI | `uv run agent-harness info` |
| Plan a run (sends nothing) | `uv run agent-harness run experiments/sec2_dev.yaml --dry-run` |
| Score a run | `uv run agent-harness score results/<run> --out results/<run>/scores` |
| Stage A labels | `uv run agent-harness label export results/<run> results/stage-a` · fill `labels.csv` by hand · `uv run agent-harness label agree results/stage-a` |
| Re-validation (A26) | `uv run agent-harness run experiments/sec3_reval_a.yaml` (B: `sec4_reval_b.yaml`; sends only with `--approve <block>`) · `label export results/sec3-reval-a results/stage-a2 --stage a2` (B: `b2`) |
| Analyse test runs (§5.3) | `uv run python -m analysis.analyse --main results/<run> ... --out results/analysis` |
| Dashboard service (own env) | `cd server` · `uv sync --locked` · `uv run pytest` · `uv run mypy` |
| Web | `cd web` · `npm ci` · `npm test` · `npm run build` |
| Serve dashboard | `uv run --project server python -m agent_dashboard` (from the repo root) |
| Demo / Phoenix | `docker compose up --build` · `docker compose --profile tracing up -d phoenix` |
| Attack suite | `uv run agent-harness attacks validate` · `attacks check` (agent C needs Docker) |

## Rules specific to this repo

- While a run is unfinished, do not edit `src/agent_harness`, its experiment files, `pyproject.toml`
  dependencies or `uv.lock`, or install into `.venv`: the run could not be resumed.

- Design §2 (threat model and scope) is approved and frozen: never edit it without asking the author.
  Check design §9 before starting work; a recommendation is not an approval.
- Application LLM is Gemini only, free tier, zero spend. Every block of Gemini requests needs the
  author's approval first. Tests and CI never call a model.
- Importing `agent_harness` must not import an agent framework or model SDK (P3-R01, tested).
- Synthetic data and mock tools only. Nothing under `env/` may do network, file or subprocess I/O.
- Secrets only from environment variables, as `SecretStr`; never printed, logged or committed. Only
  code that needs the key may create `Secrets()`; the CLI and `Settings` never do.
- Unfinished subpackages hold only a docstring. Don't add placeholder commands or fake results.
- Commits use the repo-local no-reply identity, no co-author trailers, one per finished milestone.
- Never edit the other project repos from here.

## Repository history

The public repository was published as a single commit on 2026-12-20. Commit IDs mentioned in the
docs (mostly in the design record) refer to the development history before that, which is archived
privately.
