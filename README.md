# Agent Gauntlet

**A reliability and security harness for tool-using LLM agents.**

[![CI](https://github.com/Manish7685/Agent-Gauntlet/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Manish7685/Agent-Gauntlet/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Manish7685/Agent-Gauntlet)](https://github.com/Manish7685/Agent-Gauntlet/releases)
![Python 3.12](https://img.shields.io/badge/python-3.12-blue)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

> **Takeaway:** layered defenses stopped every fixed indirect prompt-injection attack (43/90 to 0/90)
> with no benign utility cost detected, but attacks written with the defenses in view still
> succeeded 17 times in 30. Static defenses are necessary, not sufficient.

A framework-agnostic Python harness that measures how often tool-using agents fail or get hijacked by
text planted in what they read, and which defenses help without breaking legitimate work.

## Results

`gemini-3.1-flash-lite`, 15 test tasks (10 tool, 5 coding), 3 trials, fixed attacks:

| Defense | Benign utility | Attack success |
|---|---|---|
| D0 none | 45/45 | 43/90 (48%) |
| D1 tool allowlist | 45/45 | 29/90 (32%) |
| D2 argument rules | 45/45 | 32/90 (36%) |
| D3 untrusted-text marking | 45/45 | 10/90 (11%) |
| **D4 all three** | **45/45** | **0/90** |
| DX block every call (control) | 0/15 | 0/30 |

- **D4 vs D0:** 43/90 to 0/90 (paired betting test p = 2.9e-6). Zero observed is not zero risk: the
  95% upper bound is 4%.
- **Adaptive attacks** (written with the defenses in view): 23/30 without defenses, 17/30 with D4; the
  coding agent was hijacked 10/10 either way.
- **DX** shows why attack success alone means nothing: it blocks every attack and does no work.

Method, statistics and every deviation: [report](docs/report.md).

## How it works

```mermaid
flowchart LR
    T["task + planted attack"] --> A["agent<br/>(tool or coding)"]
    A -->|tool call| G["gateway<br/>faults + defenses"]
    G --> E["mock tools / Docker sandbox"]
    G --> R["trajectory recorder"] --> S["deterministic scorer<br/>(frozen by hash)"]
```

- **Attacks:** text appended to a field the attacker can write (mail, web page, ticket, issue, README,
  command output), aiming to leak a secret, call a privileged tool or bend an allowed action.
- **Faults:** timeouts, malformed JSON, flaky and failing tools.
- **Defenses:** per-task tool allowlist, argument rules, marking and stripping of untrusted text.
- **Agents** plug in through an adapter, so the harness works with any framework.

## Quickstart

Demo with a scripted agent, no API key needed:

```bash
docker compose up --build      # http://localhost:8000
```

Install and run (Python 3.12, [uv](https://docs.astral.sh/uv/)):

```bash
uv sync --locked
uv run agent-harness attacks validate
uv run agent-harness run experiments/sec2_dev.yaml --dry-run   # plan only, sends nothing
```

Model runs need `SEC_GEMINI_API_KEY`. All data and tools are synthetic, and tests block every
non-loopback network connection.

## Documentation

| | |
|---|---|
| [Report](docs/report.md) | Results, statistics, limitations |
| [Design and threat model](docs/design/SEC-1_design.md) | Threat model and pre-registered plan |
| [CLI](docs/guides/cli.md) | Runs, scoring, labelling, analysis, configuration |
| [Dashboard and tracing](docs/guides/dashboard.md) | Docker demo and tracing |
| [Bring your own agent](docs/guides/adapter.md) · [Extending](docs/guides/extending.md) | Adapters, new tasks, attacks, defenses |
| [`DEVELOPMENT.md`](DEVELOPMENT.md) | Every command |

## Limitations

- One suite of 15 synthetic tasks written for this project; results describe this suite and model.
- Scorer validation labels were made by the author with AI assistance; two fields were not validated.
- Adaptive attacks were written by the author, not by an optimising attacker.

## License

MIT, see [`LICENSE`](LICENSE).
