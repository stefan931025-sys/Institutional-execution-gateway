# Institutional Execution Gateway

[![Python 3.10](https://img.shields.io/badge/Python-3.10-blue.svg)](https://www.python.org/)
[![Docker Multi-Stage](https://img.shields.io/badge/Docker-Multi--Stage-2496ED.svg)](https://www.docker.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

Simulated asynchronous order state machine and execution replay sandbox built in Python, featuring deterministic order lifecycle validation, historical tick/order-book replay, and multi-leg risk-hedging logic.

---

## Architecture & Engineering Design

* **Deterministic Order State Machine (`core/state_machine.py`):** Manages order lifecycle transitions (`New`, `Acknowledged`, `Partial Fill`, `Filled`, `Canceled`, `Rejected`) with strict idempotency and state-validation guards.
* **Simulated Exchange & Market Replay (`src/exchange_simulator.py`, `tests/replay_harness.py`):** Replays historical tick/order-book sequences to test execution logic, slippage behavior, and multi-leg hedging triggers under simulated queue and latency assumptions.
* **Internal Execution Profiling (`scripts/benchmark_latency.py`):** Measures internal Python async event-loop overhead across simulated order-routing paths.
* **Containerized Environment (`Dockerfile`, `Multi-stage.Dockerfile`):** Reproducible sandbox runtime configured via `config.json`.

---

## Repository Structure

```text
Institutional-execution-gateway/
├── .github/workflows/      # Automated CI test suite (test.yml)
├── core/                   # Order lifecycle & state machine logic (state_machine.py)
├── scripts/                # Internal async execution profiling (benchmark_latency.py)
├── src/                    # Execution routing & exchange simulator (exchange_simulator.py)
├── tests/                  # Deterministic market replay harness (replay_harness.py)
├── clean_artifacts.py      # Log & build artifact cleanup utility
├── config.json             # Gateway & risk-limit configuration parameters
├── Dockerfile              # Standard container build
├── Multi-stage.Dockerfile  # Multi-stage container build
├── main.py                 # Sandbox entry point
├── repo_auditor.py         # Static code & repository governance audit
└── requirements.txt        # Python dependencies
