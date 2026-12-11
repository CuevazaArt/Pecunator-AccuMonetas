# Pecunator-AccuMonetas — DCA automation research project

> A personal research and automation project: a Python/FastAPI engine and a command-line interface for exploring dollar-cost-averaging (DCA) bot strategies with explicit risk controls.

[![CI](https://github.com/CuevazaArt/Pecunator-AccuMonetas/actions/workflows/ci-gate.yml/badge.svg)](https://github.com/CuevazaArt/Pecunator-AccuMonetas/actions/workflows/ci-gate.yml)
![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-engine-009688?logo=fastapi&logoColor=white)
![CLI](https://img.shields.io/badge/CLI-Click-4EAA25)
![Prometheus](https://img.shields.io/badge/metrics-Prometheus-E6522C?logo=prometheus&logoColor=white)
![Status](https://img.shields.io/badge/status-prototype-orange)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

🇪🇸 **Resumen:** proyecto personal de investigación y automatización: motor Python/FastAPI y CLI para explorar estrategias DCA (promedio de costo en dólares) con controles de riesgo. Es un prototipo para desarrollo local y pruebas en seco; no es un servicio en vivo ni ofrece resultados de rentabilidad.

## What it is

Pecunator-AccuMonetas is a "Louise DCA" bot hub. It reuses the architecture and risk-control modules of an earlier engine (PecunatorCore) and adds DCA-specific logic. It is a learning and engineering exercise in building a resilient automation service: REST API, WebSocket telemetry, persistence, observability and guard rails.

## Project status

**Prototype / research project.** It is meant for local development, dry runs and paper-style testing. This repository does not publish trading results and makes no claims about profitability. Operating it against a real exchange account is outside the scope of this public repo; if you experiment with that, do it at your own risk after reviewing the code and the checklist below.

## Key features

- DCA bot strategy ("Louise") with position-size limits and forced-close controls.
- REST API and WebSocket telemetry, metrics, structured JSON logging and SQLite persistence.
- Risk-control modules: API weight governor, API circuit breaker, daily budget guard, order ledger, symmetry guard and a crash-safe write-ahead state log.
- Honest telemetry: health and metric endpoints return real data or an explicit error, never placeholder values.
- Encrypted local credential vault (PBKDF2 + Fernet) with an audit log.
- Bearer-token authentication on operational endpoints.
- Test suite covering the runner loop, endpoints, recovery and fill handling, enforced by CI.

## Tech stack

Python 3.11 · FastAPI + Uvicorn · Click (CLI) · `python-binance` · SQLite · Prometheus client · cryptography (Fernet) · pytest · ruff · GitHub Actions.

## Quick start

```bash
# 1. Install dependencies
python -m venv .venv
.venv\Scripts\activate          # Windows (source .venv/bin/activate on Linux/macOS)
pip install -r requirements.txt

# 2. Start the engine (FastAPI + uvicorn)
python -m cli engine start

# 3. In another terminal, use the CLI against the REST API
python -m cli health
python -m cli bot list
python -m cli gateway status
python -m cli metrics
```

The API listens on `http://127.0.0.1:8000` by default (override with `PECUNATOR_API_HOST` / `PECUNATOR_API_PORT`); interactive OpenAPI docs are served at `/docs`. Add `--json` to any CLI command for machine-readable output.

Run the tests:

```bash
python -m pytest runtime/tests/ tests/ -v --tb=short
```

<details>
<summary>CLI command reference</summary>

| Command | Description |
|---|---|
| `engine start` | Start the FastAPI + uvicorn engine |
| `bot list` | List bots with their current state |
| `bot create` | Create a new DCA bot |
| `bot pause <id>` / `bot resume <id>` | Pause or resume a bot |
| `bot update <id>` | Update a bot's configuration |
| `bot delete <id>` | Shut a bot down |
| `bot pnl <id>` | P&L history of a bot |
| `bot purchases <id>` | Purchase history of a bot |
| `health` | Hub health status |
| `metrics` | Aggregated hub metrics |
| `weight` | API weight governor status |
| `hub pnl` / `hub state` | Combined P&L and state snapshot of all bots |
| `gateway start` / `gateway stop` / `gateway status` | Control or inspect the exchange gateway |
| `vault status` / `vault list` / `vault add` | Inspect or extend the encrypted credential vault |

</details>

## Architecture

- `runtime/bot/` — Louise DCA bot runner and shared base runner
- `runtime/core/` — infrastructure: WeightGovernor, ApiFuse, BotCoordinator, SymmetryGuard, BudgetGuard, OrderLedger, StateWAL
- `runtime/api/` — FastAPI routers and hub services
- `runtime/modules/` — strategy signal modules (TrendSignal, EVI)
- `runtime/connectors/` — exchange gateway
- `runtime/tests/`, `tests/` — test suites
- `cli/` — command-line client for the REST API
- `desktop_shell/` — deprecated Flutter UI, replaced by the CLI (see `desktop_shell/DEPRECATED.md`)

### Risk-control modules

| Module | Purpose | Endpoint |
|---|---|---|
| `weight_governor` | Zone-based API weight throttling (GREEN/YELLOW/RED) | `/api/v1/governor/status` |
| `api_fuse` | API circuit breaker with escalating backoff | `/api-fuse/status` |
| `bot_coordinator` | Phase-shifts bot launches to spread API load | (internal) |
| `budget_guard` | Hard daily USDT spend ceiling | `/api/v1/budget-guard/status` |
| `order_ledger` | Forensic order audit trail | `/api/v1/order-ledger/recent` |
| `symmetry_guard` | Symmetric hub watchdog with auto-recovery | (internal) |
| `state_wal` | Crash-safe, WAL-backed state persistence | (internal) |

## Security notes

- All endpoints require a bearer token (`Authorization: Bearer <token>`), auto-generated on first boot at `runtime/data/api.token`, except the Prometheus `/metrics` endpoint. Authentication can be disabled for local development with `PECUNATOR_API_AUTH_DISABLED=1`; never do that on a shared or exposed machine.
- The vault key is derived from the `PECUNATOR_VAULT_PASSPHRASE` environment variable (PBKDF2-SHA256, 100,000 iterations). Never commit passphrases, API keys or tokens; keep them in environment variables or a password manager.
- Do not expose port 8000 publicly and do not reuse API credentials across engine instances.
- CI runs a secret scan (`secret-scan.yml`) in addition to the tests.

<details>
<summary>Hardening checklist (engineering notes)</summary>

Items completed in the codebase: authentication on operational endpoints, graceful shutdown (SIGTERM/SIGINT with pending-order cancellation), orphan-order recovery tooling, vault key rotation, Prometheus metrics with structured logs, and integration tests for the bot lifecycle, stop-loss, concurrency and recovery.

Items still open (reasons this is a prototype): independent peer security review, load testing, a reviewed incident runbook and a tested backup/restore workflow.

All tunables live in `runtime/core/settings.py` and can be overridden with environment variables (price staleness, minimum balance, cooldowns, maximum position size, maximum purchases per epoch, maximum drawdown).

</details>

## Documentation

- [`CHANGELOG.md`](CHANGELOG.md) and [`docs/CHANGELOG.md`](docs/CHANGELOG.md) — change history
- [`docs/architecture-next.md`](docs/architecture-next.md) — architecture
- [`docs/repo-modules-map.md`](docs/repo-modules-map.md) — module map
- [`docs/main-runtime-boundary.md`](docs/main-runtime-boundary.md) — `main` vs `runtime` boundary
- [`docs/OPERATOR_MANUAL.md`](docs/OPERATOR_MANUAL.md) — operations notes (Spanish)
- [`docs/INCIDENT_RUNBOOK.md`](docs/INCIDENT_RUNBOOK.md) — incident runbook
- [`scripts/backup/backup_databases.ps1`](scripts/backup/backup_databases.ps1) — SQLite backup script with integrity checks and date rotation

Note: the repository language policy is Spanish for conversation and coordination, English for code, symbols and code comments.

## License

MIT — see [LICENSE](LICENSE).
