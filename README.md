# Order Lifecycle State Machine & Market-Replay Risk Sandbox

[![Execution Gateway CI](https://img.shields.io/badge/CI-passing-brightgreen.svg)](https://github.com/stefan931025-sys/Institutional-execution-gateway/actions)
[![Python 3.10](https://img.shields.io/badge/Python-3.10-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

A deterministic order-lifecycle state machine and historical market-replay risk sandbox in Python (`core/state_machine.py`, `tests/replay_harness.py`) for validating state transitions, slippage/risk rules, and runtime performance in research and simulation workflows.

---

## Architecture & Engineering Design

* **Deterministic Order State Machine (`core/state_machine.py`):** Enforces valid order state transitions (`New`, `Acknowledged`, `Partial Fill`, `Filled`, `Canceled`, `Rejected`) with idempotency checks and transition guards.
* **Market-Replay & Risk Simulation (`src/exchange_simulator.py`, `tests/replay_harness.py`):** Replays historical market sequences deterministically to evaluate fill/slippage assumptions, risk limits, and multi-leg hedging rules under controlled scenarios.
* **Runtime & Latency Profiling (`scripts/benchmark_latency.py`):** Measures internal Python event-loop and processing overhead across simulation runs to identify bottlenecks.
* **Containerized Environment (`Dockerfile`, `Multi-stage.Dockerfile`, `config.json`):** Provides reproducible local and multi-stage container builds configured via `config.json`.

---

## Repository Structure

```text
Institutional-execution-gateway/
├── .github/
│   └── workflows/
│       └── test.yml                  # GitHub Actions automated test workflow
├── core/
│   └── state_machine.py              # Order lifecycle & state-validation logic
├── scripts/
│   └── benchmark_latency.py          # Runtime & event-loop profiling script
├── src/
│   └── exchange_simulator.py         # Market-replay & risk simulation module
├── tests/
│   └── replay_harness.py             # Deterministic replay test harness
├── .gitignore
├── clean_artifacts.py                # Build & log artifact cleanup utility
├── config.json                       # Simulation & risk-limit configuration
├── Dockerfile                        # Standard container build
├── LICENSE
├── main.py                           # Sandbox entry point
├── Multi-stage.Dockerfile            # Multi-stage container build
├── README.md                         # Sandbox documentation
├── repo_auditor.py                   # Static AST analysis governance tool
└── requirements.txt                  # Python dependencies
