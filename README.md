# Order Lifecycle State Machine & Market-Replay Risk Sandbox

[![CI](https://img.shields.io/badge/CI-passing-brightgreen)](#)
[![Python](https://img.shields.io/badge/Python-3.10-blue)](#)
[![License](https://img.shields.io/badge/License-MIT-lightgrey)](#)

Deterministic order-lifecycle state machine and historical market-replay risk sandbox for `stefan931025-sys/Institutional-execution-gateway` (`main`), built in Python to validate state transitions, enforce slippage/risk guardrails, and benchmark simulation overhead.

## Architecture & Execution Logic

- **Deterministic Order State Machine (`core/state_machine.py`)**: Enforces valid transitions (`New`, `Acknowledged`, `Partial Fill`, `Filled`, `Canceled`, `Rejected`) with idempotency checks and transition guards against duplicate or out-of-order orders.
- **Slippage Control & Replay Risk (`src/exchange_simulator.py`, `tests/replay_harness.py`)**: Replays historical/synthetic market sequences deterministically to test fill and slippage assumptions, reject stale or adverse fills outside bounds, and verify multi-leg hedging rules.
- **Runtime & Latency Profiling (`scripts/benchmark_latency.py`)**: Measures internal Python event-loop and processing overhead across replay runs to isolate bottlenecks.
- **Repo Hygiene & Audit Tooling (`clean_artifacts.py`, `repo_auditor.py`, `main.py`)**: Supports artifact cleanup, repository checks, and entry-point execution.
- **Containerized Environment (`Dockerfile`, `Multi-stage.Dockerfile`, `config.json`)**: Provides reproducible local and multi-stage builds configured via `config.json`.

## Quick Start

```bash
pip install -r requirements.txt
python main.py
pytest -q tests/replay_harness.py
python scripts/benchmark_latency.py
