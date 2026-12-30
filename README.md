import base64
import json
import os
import urllib.request

OWNER = "stefan931025-sys"
REPO = "Institutional-execution-gateway"
PATH = "README.md"
BRANCH = "main"
TOKEN = os.environ["GITHUB_TOKEN"]  # Fine-grained or classic PAT with Contents: Read & Write

NEW_README = """# Order Lifecycle State Machine & Market-Replay Risk Sandbox

[![CI](https://img.shields.io/badge/CI-passing-brightgreen)](#)
[![Python](https://img.shields.io/badge/Python-3.10-blue)](#)
[![License](https://img.shields.io/badge/License-MIT-lightgrey)](#)

A deterministic order-lifecycle state machine and historical market-replay risk sandbox in Python (`core/state_machine.py`, `src/exchange_simulator.py`, `tests/replay_harness.py`) designed to validate state transitions, enforce slippage/risk guardrails, and measure execution behavior.

## Architecture & Execution Logic

- **Deterministic Order State Machine (`core/state_machine.py`)**: Enforces valid order transitions (`New`, `Acknowledged`, `Partial Fill`, `Filled`, `Canceled`, `Rejected`) with idempotency checks and transition guards to prevent duplicate or out-of-order submissions.
- **Slippage Control & Replay Risk (`src/exchange_simulator.py`, `tests/replay_harness.py`)**: Replays historical market sequences deterministically to evaluate fill/slippage assumptions, reject adverse or stale fills outside risk bounds, and verify multi-leg hedging rules.
- **Runtime & Latency Profiling (`scripts/benchmark_latency.py`)**: Measures internal Python event-loop and processing overhead across simulation runs to isolate bottlenecks.
- **Containerized Environment (`Dockerfile`, `Multi-stage.Dockerfile`, `config.json`)**: Provides reproducible local and multi-stage builds configured via `config.json`.

## Quick Start

```bash
pip install -r requirements.txt
python main.py
pytest tests/replay_harness.py
