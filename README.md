# 📊 Trader Performance vs Market Sentiment  
### Primetrade.ai – Data Science Intern Round-0 Assignment

---

## 📌 Project Overview

This project analyzes how Bitcoin market sentiment (Fear/Greed Index) influences trader behavior and performance on Hyperliquid.

The objective is to uncover sentiment-driven performance patterns and propose actionable trading strategies based on regime changes.

---

## 📂 Datasets Used

### 1️⃣ Bitcoin Market Sentiment (Fear/Greed Index)
- Date
- Classification (Extreme Fear → Extreme Greed)

### 2️⃣ Historical Trader Data (Hyperliquid)
Includes:
- Account
- Coin
- Execution Price
- Size (USD & Tokens)
- Side (Buy/Sell)
- Timestamp
- Closed PnL
- Trade identifiers

After cleaning and daily alignment, the merged dataset contains **35,864 sentiment-aligned trades**.

---

## ⚙️ Methodology

### 🔹 Data Preparation
- Cleaned column names
- Checked missing values and duplicates
- Converted timestamps to daily level
- Merged trader and sentiment datasets on date
- Validated alignment and data consistency

### 🔹 Feature Engineering
Created key performance and behavioral metrics:

- Daily PnL per trader
- Win rate (profitable trade ratio)
- Average trade size (USD)
- Daily trade count
- Long/Short ratio
- PnL volatility (used as drawdown proxy)

### 🔹 Trader Segmentation
Traders were categorized into:

- Large vs Small traders (based on median trade size)
- Frequent vs Infrequent traders
- Consistent vs Inconsistent traders (based on PnL volatility)

---

## 📊 Key Insights

### 1️⃣ Profitability Peaks During Extreme Greed

Extreme Greed regimes show the highest average PnL and improved win rates, indicating that momentum-driven environments favor directional trading.

---

### 2️⃣ Fear Regimes Suppress Performance

Fear and Extreme Fear periods exhibit lower profitability and reduced win rates, reflecting increased uncertainty and defensive positioning.

---

### 3️⃣ Higher Returns Come With Higher Risk

Although Extreme Greed produces stronger returns, it also shows elevated PnL volatility, implying increased dispersion and drawdown risk.

---

### 4️⃣ Trader Behavior Shifts With Sentiment

- Trade sizes increase during Greed regimes (higher risk appetite).
- Directional bias adjusts across sentiment phases.
- Larger and inconsistent traders show amplified volatility during extreme regimes.

---

## 💡 Strategy Recommendations

### ✅ Regime-Based Capital Allocation
Increase exposure during Extreme Greed regimes while tightening stop-loss controls due to higher volatility.

### ✅ Defensive Positioning During Fear
Reduce position size and avoid aggressive exposure during Fear/Extreme Fear regimes.

### ✅ Segment-Aware Risk Management
Apply stricter risk controls for large and inconsistent traders during high-volatility sentiment regimes.

---

## 📈 Outputs Included

The notebook contains:

- Performance summary tables
- Sentiment-wise PnL comparison charts
- Win rate analysis
- Trade size distribution plots
- Long/Short bias tables
- Trader segmentation analysis
- Optional predictive modeling
1. Clone the repository:
