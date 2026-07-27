# 📈 ML Portfolio Optimization Engine

A Machine Learning-powered portfolio optimization engine that predicts future ETF prices, estimates expected returns, and intelligently allocates capital to maximize portfolio performance.

---

## 🚀 Overview

This project is inspired by the research paper **"SciPhy Reinforcement Learning for Portfolio Optimization"** by **Igor Halperin** and **Andrey Itkin**.

The paper proposes an advanced portfolio optimization framework but assumes that future asset returns are already available. This project bridges that gap by building an end-to-end prediction pipeline that forecasts future prices, estimates expected returns, and performs dynamic portfolio allocation.

---

## ✨ Features

- Historical ETF market data collection
- Technical indicator & feature engineering
- Machine Learning-based future price prediction
- Predicted return estimation
- Trend prediction (Bullish/Bearish)
- Dynamic portfolio allocation
- Portfolio rebalancing
- Historical backtesting framework
- ETF ranking based on predicted returns

---

## ⚙️ How It Works

```
Historical Data
        │
        ▼
Feature Engineering
        │
        ▼
ML Price Prediction
        │
        ▼
Predicted Returns
        │
        ▼
Trend Prediction
        │
        ▼
ETF Ranking
        │
        ▼
Portfolio Optimization
        │
        ▼
Backtesting
```

---

## 📊 Portfolio Allocation Modes

### 🟢 New Allocation
Allocates newly invested capital across ETFs based on predicted returns.

### 🔄 In-House Allocation
Rebalances an existing portfolio by redistributing current holdings toward ETFs with higher expected returns.

---

## 📈 Backtesting

The engine includes a historical backtesting framework to evaluate the effectiveness of the allocation strategy.

Current observations:

- Best performance on **1-Day** horizon
- Best performance on **1-Week** horizon
- Designed primarily for **ETF portfolios**

---

## 🛠 Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- yFinance
- Matplotlib
- Financial Time Series Analysis
- Machine Learning

---

## 🧠 Challenges

### Predicting Returns

Directly predicting financial returns produced poor results because returns are highly volatile.

The final solution predicts future prices first and then derives:

- Expected Returns
- Market Trend

from the predicted prices.

---

### Portfolio Optimization

The original objective was to build a Reinforcement Learning-based allocator.

However, most publicly available RL implementations focused on gaming environments rather than portfolio optimization.

To solve this, a custom mathematical weighting algorithm was developed that converts predicted returns into optimized portfolio weights.

---

## 🔮 Future Improvements

- Deep Reinforcement Learning allocator
- Risk-adjusted optimization
- Transaction cost modeling
- Live portfolio management
- Multi-objective optimization
- Real-time deployment

---

## 📚 Research Inspiration

**SciPhy Reinforcement Learning for Portfolio Optimization**

**Authors:** Igor Halperin & Andrey Itkin

---

> *Research inspires ideas. Engineering turns them into working systems.*
