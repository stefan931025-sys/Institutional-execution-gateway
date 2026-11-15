# Hybrid Volatility Forecasting Engine

![CI Workflow](https://github.com/stefan931025-sys/hybrid-volatility-forecasting/actions/workflows/ci.yml/badge.svg)
![Python Version](https://img.shields.io/badge/python-3.10%2B-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

Systematic risk architecture combining GARCH(1,1) parametric volatility models and LSTM neural networks to map out-of-sample parametric Value-at-Risk (VaR) boundaries.

## 🚀 Institutional Audit & Quantitative Refactoring

This repository was systematically updated to transition the core forecasting pipeline from a basic machine learning script into an institutional-grade, production-ready risk management framework.

### 1. Elimination of Look-Ahead Bias (`model_main.py` -> `model_v2.py`)
* **Legacy Vulnerability:** The initial iteration calibrated GARCH(1,1) parameters across the entire historical data sample before generating volatility inputs for the LSTM neural network, inadvertently leaking future variance structures into past data points.
* **Production Refactor:** Implemented a strict rolling-window calibration loop. The GARCH model is now re-calibrated dynamically at each time step using only historical information available up to that day, simulating an authentic live trading desk environment.

### 2. Resolution of Data & Scaler Leakage
* **Legacy Vulnerability:** Data preprocessing via `MinMaxScaler` was applied globally across the dataset before isolating train and test sets, allowing out-of-sample statistical boundaries to influence training data.
* **Production Refactor:** Enforced absolute data isolation. Scaling parameters are fitted strictly on the training partition and merely applied as a passive transform to out-of-sample validation sequences.

### 3. Integration of Parametric Risk Backtesting Engine (`backtest_engine.py`)
To validate the predictive power of the refactored hybrid model, a formal risk management suite was integrated to translate volatility forecasts into actionable metrics:
* **Parametric VaR:** Generates daily 95% and 99% Parametric Value at Risk thresholds using dynamic predicted conditional standard deviations ($\hat{\sigma}_{t+1}$).
* **Regulatory Backtesting:** Establishes the mathematical baseline for regulatory backtesting (Kupiec Proportion of Failures coverage test) to analyze the frequency and independence of VaR exceptions during market stress.

---

## 📊 Mathematical Specifications

### 1. Dynamic Rolling GARCH(1,1) Variance

$$\sigma_t^2 = \omega + \alpha \varepsilon_{t-1}^2 + \beta \sigma_{t-1}^2 \quad \text{subject to } \alpha + \beta < 1$$

### 2. Hybrid LSTM Signal Fusion & Forecast

$$\hat{\sigma}_{t+1} = \Phi_{\text{LSTM}}\left(\sigma_t^2, r_t, r_{t-1}, \dots; \theta\right)$$

### 3. Parametric Value at Risk (VaR) & Kupiec POF Test

$$\text{VaR}_{\alpha, t} = \mu_t + z_{\alpha} \hat{\sigma}_{t+1}$$

$$\text{LR}_{\text{POF}} = -2 \ln \left[ \frac{(1 - p)^{T - N} p^N}{\left(1 - \frac{N}{T}\right)^{T - N} \left(\frac{N}{T}\right)^N} \right] \sim \chi^2(1)$$

Where $T$ is the total backtest observations, $N$ is the number of VaR exceptions, and $p$ is the theoretical failure probability ($1 - \text{confidence level}$).

---

## 📁 Repository Structure

```text
hybrid-volatility-forecasting/
├── .github/
│   └── workflows/
│       └── ci.yml                 # GitHub Actions automated test workflow
├── src/
│   └── black_litterman_optimizer.py # Portfolio optimization modules
├── backtest_engine.py             # Parametric VaR & Kupiec POF backtester
├── generate_sample_data.py        # Synthetic return series generator
├── master_pipeline.py             # End-to-end orchestration pipeline
├── model_main.py                  # Baseline hybrid architecture
├── model_v2.py                    # Refactored zero-lookahead GARCH-LSTM model
├── publish_linkedin.py            # Automated reporting utility
├── repo_auditor.py                # Static AST analysis governance tool
├── run_pipeline.py                # Pipeline execution entry point
├── stress_test_simulation.py      # Monte Carlo tail-risk simulator
├── requirements.txt               # Python dependencies
└── README.md                      # System documentation
