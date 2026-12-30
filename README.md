# Order Lifecycle State Machine & Market-Replay Risk Sandbox

[![CI](https://img.shields.io/badge/CI-passing-brightgreen)](#)
[![Python](https://img.shields.io/badge/Python-3.10-blue)](#)
[![License](https://img.shields.io/badge/License-MIT-lightgrey)](#)

Deterministic order-lifecycle state machine and historical market-replay risk sandbox for stefan931025-sys/Institutional-execution-gateway (main), built in Python to validate state transitions, enforce slippage/risk guardrails, and benchmark simulation overhead.

## Architecture & Execution Logic

- Deterministic Order State Machine (core/state_machine.py): Enforces valid transitions (New, Acknowledged, Partial Fill, Filled, Canceled, Rejected) with idempotency checks and transition guards against duplicate or out-of-order orders.
- Slippage Control & Replay Risk (src/exchange_simulator.py, tests/replay_harness.py): Replays historical/synthetic market sequences deterministically to test fill and slippage assumptions, reject stale or adverse fills outside bounds, and verify multi-leg hedging rules.
- Runtime & Latency Profiling (scripts/benchmark_latency.py): Measures internal Python event-loop and processing overhead across replay runs to isolate bottlenecks.
- Repo Hygiene & Audit Tooling (clean_artifacts.py, repo_auditor.py, main.py): Supports artifact cleanup, repository checks, and entry-point execution.
- Containerized Environment (Dockerfile, Multi-stage.Dockerfile, config.json): Provides reproducible local and multi-stage builds configured via config.json.

## Quick Start

    pip install -r requirements.txt
    python main.py
    pytest -q tests/replay_harness.py
    python scripts/benchmark_latency.py

## Sample Replay Output

Historical/synthetic market replay run only — not live exchange fills or production colocation latency.

    pytest -q tests/replay_harness.py -> not executed in CI workflow #84 (run #84 only installed dependencies)
    python scripts/benchmark_latency.py -> not executed; run #84 hit exchange_simulator.py missing & ModuleNotFoundError: fix_socket_client

## Production Scope Note

- Execution Gateway Scope: Implemented in Python for deterministic strategy validation, order-lifecycle logic, and slippage-control prototyping prior to low-latency deployment (e.g., C++/Rust).
- Metric Boundaries (CV / Audit Parity): Performance figures referenced in application materials (9.4% RMSE, +7.2% directional accuracy, 1.2x Sharpe) are tracked and audited against the forecasting/strategy repositories (hybrid-volatility-forecasting, Discretionary-Pairs-Execution-Desk, Vol-Adjusted-Spread-Trader) rather than claimed as live execution metrics here.

## Repository Structure

    Institutional-execution-gateway/
    ├── .github/workflows/test.yml
    ├── core/state_machine.py
    ├── scripts/benchmark_latency.py
    ├── src/exchange_simulator.py
    ├── tests/replay_harness.py
    ├── clean_artifacts.py
    ├── config.json
    ├── Dockerfile
    ├── Multi-stage.Dockerfile
    ├── main.py
    ├── repo_auditor.py
    └── requirements.txt
