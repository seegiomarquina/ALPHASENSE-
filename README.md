# AlphaSense AI — Financial Intelligence Research Engine

**An advanced quantitative analytics and machine learning framework for market prediction, financial risk analysis, portfolio optimization, and explainable investment research.**

## Overview

AlphaSense AI is a multi-module financial intelligence research project that integrates machine learning, statistical analysis, quantitative finance, and algorithmic problem-solving into a unified analytical framework.

The system explores historical market behaviour, predicts short-term market direction, identifies market regimes, evaluates portfolio risk, detects unusual trading activity, and investigates model decisions through explainable AI.

Rather than focusing exclusively on price prediction, AlphaSense AI approaches financial markets through multiple analytical dimensions, combining predictive modelling with risk assessment and quantitative research.

**Note:** This implementation uses synthetically generated financial data for experimentation and methodological demonstration. It does not represent a validated live-market trading system.

## Key Capabilities

### 1. Exploratory Financial Data Analysis
- Historical price and trading-volume analysis.
- Daily return distribution.
- Market trend visualization.
- Statistical summaries and correlation-oriented analysis.

### 2. Technical Indicator Engineering
Development of financial features including:
- Simple Moving Averages (SMA).
- Exponential Moving Averages (EMA).
- Relative Strength Index (RSI).
- Moving Average Convergence Divergence (MACD).
- Historical volatility.
- Price momentum.
- Drawdown.
- Volume-based indicators.

### 3. Machine Learning Prediction Engine

An XGBoost classification model predicts whether the next trading session's closing price will be higher than the current session's closing price.

Model evaluation includes:
- Accuracy.
- Precision.
- Recall.
- F1 Score.
- ROC-AUC.
- Confusion Matrix.
- Feature Importance.

Chronological train-test splitting is used to preserve temporal ordering.

### 4. Market Regime Detection

K-Means clustering identifies distinct market behaviour patterns using return, volatility, momentum, and drawdown characteristics.

The objective is to explore differences between bullish, bearish, and relatively neutral market conditions.

### 5. Financial Risk Intelligence

The project implements:
- Historical Value at Risk (VaR).
- Expected Shortfall.
- Annualized volatility.
- Dynamic risk scoring.
- Maximum drawdown analysis.

### 6. Monte Carlo Simulation

A Monte Carlo framework generates thousands of potential future price paths using estimated historical return characteristics.

The analysis examines:
- Simulated price distributions.
- 30-day price scenarios.
- 5th, 50th, and 95th percentile outcomes.

### 7. Portfolio Optimization

An illustrative multi-asset portfolio optimization experiment evaluates randomly sampled asset allocations using:

- Expected annualized returns.
- Portfolio covariance.
- Annualized volatility.
- Sharpe Ratio.
- Simulated efficient-frontier analysis.

### 8. Market Anomaly Detection

Isolation Forest identifies unusual observations based on return behaviour, volatility, trading volume, and price-range characteristics.

### 9. Walk-Forward Validation

Chronological validation experiments assess model performance across multiple expanding training windows.

This provides additional insight into temporal performance stability.

### 10. Explainable AI

SHAP (SHapley Additive exPlanations) is used to investigate feature contributions and understand which financial indicators influence the model's predictions.

Additional analyses examine:
- Bullish versus bearish prediction characteristics.
- Prediction confidence segmentation.
- Risk-adjusted signal scores.

## Data Structures and Algorithms

**Problem: Sliding Window Maximum Profit**

The project implements a monotonic deque-based algorithm to identify the maximum achievable buy-to-sell price difference within a fixed-length trading window.

**Approach:**
1. Maintain a deque of candidate minimum purchase-price indices.
2. Remove indices outside the current window.
3. Calculate potential profit using the minimum available purchase price.
4. Maintain the deque in increasing price order.
5. Track the maximum profit and corresponding buy/sell indices.

| Complexity | Result |
|---|---|
| Time | O(N) |
| Space | O(K) |

This demonstrates the application of an optimized data structure to a practical financial analysis problem.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib |
| Machine Learning | XGBoost, Scikit-learn |
| Explainable AI | SHAP |
| Clustering | K-Means |
| Anomaly Detection | Isolation Forest |
| Optimization | NumPy-based portfolio simulation |
| Model Persistence | Joblib |
| Environment | Google Colab |

## Project Structure

```text
AlphaSense_AI/
│
├── models/
│   ├── alphasense_xgboost.pkl
│   ├── regime_scaler.pkl
│   ├── market_regime_model.pkl
│   ├── anomaly_detector.pkl
│   └── model_features.json
│
├── outputs/
│   ├── market_analysis.csv
│   ├── feature_importance.csv
│   ├── shap_feature_importance.csv
│   ├── model_metrics.csv
│   ├── backtest_metrics.csv
│   ├── backtest_results.csv
│   ├── market_regimes.csv
│   ├── market_anomalies.csv
│   ├── monte_carlo_simulations.csv
│   ├── value_at_risk.csv
│   ├── optimal_portfolio.csv
│   ├── walk_forward_validation.csv
│   ├── confidence_analysis.csv
│   ├── risk_adjusted_signals.csv
│   ├── intelligence_report.json
│   ├── final_project_summary.json
│   └── executive_research_report.txt
│
└── package_manifest.json
```

The trained model files are included when they fit within the distribution package size limit.

## Execution

The project is designed for Google Colab.

1. Open the project notebook in Google Colab.
2. Execute the main implementation cell.
3. Execute the Advanced Intelligence Lab.
4. Execute the Explainability and Decision Intelligence module.
5. Review the generated research outputs.
6. Run the GitHub packaging cell to generate a compact ZIP archive.

Dependencies are installed automatically where required by the notebook.

## Research Limitations

- The market dataset is synthetically generated and does not represent actual exchange-listed securities.
- Model performance on synthetic data cannot establish real-world predictive accuracy.
- Monte Carlo results depend on historical return-distribution assumptions.
- Portfolio optimization uses illustrative simulated assets.
- Transaction costs, liquidity constraints, taxes, slippage, and market impact are not fully modelled.
- Walk-forward validation provides a preliminary temporal evaluation, not proof of deployment readiness.
- Anomaly detection identifies statistical irregularities, not necessarily genuine market manipulation or trading events.

Real-world validation requires reliable historical market data, realistic execution assumptions, and independent out-of-sample evaluation.

## Project Objective

AlphaSense AI demonstrates how machine learning, quantitative finance, statistical modelling, explainable AI, and data structures can work together to investigate complex financial problems.

The project emphasizes analytical depth, model evaluation, interpretability, and systematic risk assessment rather than treating prediction accuracy as the only measure of success.

## Disclaimer

This project is developed for educational, experimental, and research purposes only. It does not provide financial advice, investment recommendations, or guaranteed market predictions.

---

**Project:** AlphaSense AI  
**Domain:** Data Science | Machine Learning | Quantitative Finance  
**Environment:** Google Colab  
**Status:** Research Prototype
