# Gini Index vs S&P 500 (1963–2022)

This mini-project explores the relationship between the Gini Index — a standard measure of income inequality — and the S&P 500 stock index across the United States between 1963 and 2022.  
It was developed as a personal learning exercise to practice data analysis, data visualization, and linear regression using Python.

---

## Objectives

- Load, clean and visualize historical data from two sources: income inequality and stock prices.
- Compare the evolution of both indicators over 60 years.
- Test whether rising inequality (as measured by the Gini Index) is associated with changes in stock market performance.
- Learn how to build and interpret a basic linear regression model using Python.

---

## Tools and Libraries

- `pandas` – for data loading and manipulation
- `numpy` – for numeric operations
- `matplotlib` – for custom visualizations
- `yfinance` – for downloading financial market data
- `scikit-learn` – for building and interpreting a linear regression model

---

## Main Steps

### 1. Data Preparation
- Gini Index data was loaded from a CSV file (source: FRED, `SIPOVGINIUSA`).
- S&P 500 data was downloaded with `yfinance` and converted into **annual averages**, to match the yearly frequency of the Gini Index.

### 2. Visualization
- Created individual line plots of each variable over time.
- Built a dual-axis chart to compare both series on a common timeline.

### 3. Linear Regression
- Fitted a simple linear regression with:
  - **X (independent variable)**: Gini Index
  - **y (dependent variable)**: Average annual S&P 500 closing price
- Estimated model: S&P500 = -11724.76 + 325.62 * Gini

- Coefficient of determination: **R² = 0.531**

---

## Interpretation

The regression suggests a **positive association** between income inequality and stock market growth:  
> A one-point increase in the Gini Index is associated with a 325-point rise in the S&P 500, on average.

However, this should be interpreted as a **descriptive** relationship, not a causal one.  
Also, the very different scales of the two indicators (Gini ranges from 35–42 vs S&P500 from 60 to 4000+) make it hard to draw conclusions from visualizations alone — hence the use of a regression model.

---

## Model Limitations

This analysis is **highly simplified** and subject to several key limitations:

1. **Variable Selection**  
 The Gini Index may not be the best or only way to measure economic inequality. Other indicators (e.g., top income shares, wealth concentration, capital gains distribution) might reveal different dynamics.

2. **Omitted Variables**  
 The model ignores major drivers of the stock market: interest rates, inflation, corporate profits, monetary policy, geopolitical shocks, etc.

3. **Direction of Influence**  
 It's unclear if higher inequality affects stock prices, or if rising stock prices (which benefit the wealthy) drive higher inequality.

4. **Trends and Non-stationarity**  
 Both variables show long-term upward trends. Without detrending or using percentage changes (returns), the regression may capture a spurious correlation.

5. **Linearity Assumption**  
 The model assumes a straight-line relationship. In reality, the effect might be nonlinear or vary over time.

---

## Conclusion

This project is a first step in exploring the complex relationship between economic inequality and financial markets.  
It offers a basic framework to continue experimenting with:

- Lagged variables or rolling correlations
- Other measures of inequality
- Time-series models like ARIMA or VAR
- Economic returns instead of index levels

---

## Author

Project by **Arnau Santanach**  
Built as part of a personal journey to learn Python and improve data analysis skills.