# Financial Time-Series Analysis: Apple Stock (AAPL)

## 📊 Project Overview
This project showcases a complete **Data Analysis and Feature Engineering pipeline** built in Python. It focuses on historical price data for **Apple Inc. (AAPL) from 2020-01-01 to 2025-10-30** to analyze **trend, momentum, and risk**, serving as a foundational case study in quantitative financial analysis.

---

## ✨ Key Analytical Insights

The analysis translates technical indicators into actionable financial conclusions:

* **Confirmed Bullish Trend:** The analysis reveals a **strong, established bullish trend** at the end of the period. This is confirmed by the **20-day Moving Average ($\approx \$269.00$) trading above the 50-day Moving Average ($\approx \$264.53$)**. This MA crossover signals healthy upward momentum.

* **Momentum Check:** The 14-day **Relative Strength Index (RSI) currently sits at $\approx 58.18$**, which indicates the stock has strong momentum but is approaching the **Overbought threshold (70)**. This suggests a potential short-term pullback or consolidation may be due.

* **Risk Profile:** The **annualized volatility** for the measured period was calculated at approximately **$30.37\%$**. This shows that $\text{AAPL}$ carries a moderate-to-high level of risk for a large-cap stock, a risk historically compensated by significant long-term growth.

---

## 🛠️ Technical Workflow and Features

The project workflow follows standard analytical practice, from data acquisition to feature creation and visualization.

### 1. Data Acquisition and Cleaning
* **Source:** Historical Adjusted Closing Prices retrieved directly using the `yfinance` library.
* **Cleaning:** Handled real-world data issues, including addressing the initial `NaN` value in the Daily Returns calculation and resolving index structure for multi-level data extraction.

### 2. Feature Engineering
New, high-value analytical columns were derived from the raw price data:
* `Daily Return`: Percentage change in price.
* `MA20`, `MA50`: 20-day and 50-day Simple Moving Averages for trend analysis.
* `RSI`: 14-day Relative Strength Index, a momentum oscillator.

### 3. Deliverables
* **Analyzed Data:** A cleaned CSV file containing all original data plus calculated indicators (`AAPL_cleaned_data_with_rsi.csv`).
* **Visualization:** A custom **multi-panel visualization** generated using `matplotlib` to simultaneously track price, trend, and momentum.

---

## 💻 Technologies Used

* **Language:** Python 3.x
* **Core Libraries:** `pandas`, `numpy`
* **Data Acquisition:** `yfinance`
* **Visualization:** `matplotlib`

---

## ▶️ How to Run the Project

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/amara2002/Financial_Data_Analysis-.git](https://github.com/amara2002/Financial_Data_Analysis-.git)
    cd Financial_Data_Analysis-
    ```
2.  **Install dependencies:**
    ```bash
    pip install pandas numpy yfinance matplotlib
    ```
3.  **Execute the main script:**
    ```bash
    python Financial_Data_Analysis
    ```
