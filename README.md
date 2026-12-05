# ACB Stock Price Forecasting Using ARIMA-GARCH

## 1. Project Overview

This project applies ARIMA and GARCH models to analyze and forecast the stock price of Asia Commercial Bank (ACB) in the Vietnamese stock market from 2015 to 2025.

The project focuses on financial time series analysis, stock price forecasting, volatility modeling, and financial risk assessment using Stata.

- **Project type:** Academic Group Project
- **University:** Hanoi University of Industry
- **Course:** Forecasting and Data Analysis
- **Completion date:** February 2026
- **Main tool:** Stata

## 2. Business Problem

Stock prices are influenced by market conditions, economic events, investor behavior, and financial uncertainty.

Traditional forecasting models may capture price movements but do not adequately account for changes in market volatility.

This project combines ARIMA and GARCH models to analyze expected stock returns and conditional volatility, providing insights into short-term price movements and financial risk.

## 3. Project Objectives

- Analyze historical stock price movements of ACB.
- Perform data cleaning and exploratory data analysis.
- Examine the stationarity of financial time series.
- Identify and compare suitable ARIMA models.
- Detect volatility clustering and ARCH effects.
- Develop a combined ARIMA-GARCH model.
- Generate a 30-day stock price forecast.
- Provide insights for investment analysis and risk management.

## 4. Dataset

The dataset contains historical daily stock trading information for ACB.

| Attribute | Description |
|---|---|
| Stock symbol | ACB |
| Company | Asia Commercial Bank |
| Market | Vietnam Stock Market |
| Start date | January 5, 2015 |
| End date | December 31, 2025 |
| Total observations | 2,743 |
| Frequency | Daily trading data |
| Data format | CSV |

### Dataset Features

| Variable | Description |
|---|---|
| Date | Trading date |
| Close | Closing stock price |
| Open | Opening stock price |
| High | Highest daily stock price |
| Low | Lowest daily stock price |
| Volume | Trading volume |
| Change | Daily percentage price change |

The closing price was used as the primary variable for time series modeling.

## 5. Technologies and Methods

### Software

- Stata
- Microsoft Excel

### Statistical Methods

- Descriptive Statistics
- Exploratory Data Analysis (EDA)
- Time Series Analysis
- Augmented Dickey-Fuller Test (ADF)
- Autocorrelation Function (ACF)
- Partial Autocorrelation Function (PACF)
- Akaike Information Criterion (AIC)
- ARCH-LM Test
- Portmanteau Test
- ARIMA Modeling
- GARCH Modeling
- Dynamic Forecasting
- Data Visualization

## 6. Project Workflow

1. Data Collection
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis
4. Log-Price and Log-Return Transformation
5. Stationarity Testing
6. ARIMA Model Identification
7. Model Comparison and Selection
8. Residual Diagnostics
9. ARMA-GARCH Model Estimation
10. 30-Day Stock Price Forecasting
11. Result Visualization and Interpretation

## 7. Data Preprocessing

The historical stock dataset was prepared through the following steps:

- Converted trading dates into Stata date format.
- Sorted observations in chronological order.
- Standardized variable names and numerical formats.
- Processed stock prices and trading volume.
- Checked missing values.
- Established the time series structure.
- Generated log-price and log-return variables.

Log-return transformation was applied to prepare the financial time series for ARIMA and GARCH modeling.

## 8. Exploratory Data Analysis

Descriptive statistics were used to examine stock price movements, trading activity, and market volatility.

### Key Findings

- The dataset contains 2,743 historical trading observations.
- The average closing price was approximately VND 15,318.
- The minimum closing price was approximately VND 3,989.
- The maximum closing price reached VND 30,360.
- The average daily percentage price change was approximately 0.083%.
- Daily percentage price changes exhibited heavy-tailed behavior, indicating exposure to extreme market movements.

These findings motivated the application of GARCH modeling to financial volatility.

## 9. Stationarity Testing

The Augmented Dickey-Fuller test was applied to the log-return series.

| Metric | Result |
|---|---:|
| ADF test statistic | -43.789 |
| Reported p-value | 0.0000 |
| Significance level | 1% |
| Conclusion | Stationary |

The results indicated that the log-return series was stationary and suitable for ARMA modeling without additional differencing.

## 10. ARIMA Model Selection

Several candidate models were evaluated:

- ARIMA(1,0,0)
- ARIMA(2,0,0)
- ARIMA(1,0,1)
- ARIMA(2,0,1)

Model selection was based on the Akaike Information Criterion (AIC).

ARIMA(1,0,1), equivalent to ARMA(1,1) on the stationary return series, was selected as the mean model.

| Metric | Result |
|---|---|
| Selected model | ARMA(1,1) |
| AIC | -11,215.28 |
| Portmanteau test p-value | 0.7820 |

The residual diagnostic results provided no statistically significant evidence of remaining autocorrelation at the 5% significance level.

## 11. ARMA-GARCH Model

The report identified ARCH effects in the financial return series, motivating the inclusion of a GARCH component.

### Final Model

**ARMA(1,1)-GARCH(1,1)**

The combined model consists of two components:

| Component | Purpose |
|---|---|
| ARMA(1,1) | Model expected stock returns |
| GARCH(1,1) | Model conditional variance and market volatility |

This approach allows the simultaneous analysis of expected returns and financial uncertainty.

## 12. Stock Price Forecasting

The selected ARMA-GARCH model was used to generate a 30-day simulated stock price forecast for January 2026.

### Forecast Results

- The simulated stock price generally fluctuated around VND 23,000–24,000.
- Temporary declines toward VND 22,200–22,500 were observed in the simulated forecast.
- The forecast suggested relatively stable short-term price movements without a sustained upward or downward trend.

The forecast represents a model-based simulation rather than a guaranteed future market outcome.

## 13. Business and Financial Insights

The project demonstrates potential applications of financial time series analysis in:

- Investment decision support
- Stock price trend analysis
- Market volatility monitoring
- Portfolio risk management
- Financial planning
- Short-term market forecasting

The GARCH component provides additional information about conditional volatility that is not captured by a standalone ARMA mean model.

## 14. Repository Contents

| File | Description |
|---|---|
| README.md | Project overview, methodology, and key findings |
| BCTH(1).pdf | Full academic project report, including Stata commands, statistical results, charts, and appendices |

The original standalone Stata do-file is currently unavailable. The project report preserves the documented analysis workflow and statistical outputs.

## 15. Limitations and Future Improvements

### Limitations

- The model relies primarily on historical stock prices and returns.
- External economic and market factors were not incorporated.
- Unexpected financial shocks may not be adequately captured.
- Out-of-sample forecast accuracy metrics such as MAE, RMSE, and MAPE were not reported.
- Calendar-day gaps in the original time series setup may affect lag calculations and model estimation.
- The original standalone Stata code is unavailable, limiting reproducibility.

### Future Improvements

- Reconstruct and validate the original Stata do-file.
- Improve trading-day time series indexing.
- Perform out-of-sample testing and rolling-window validation.
- Compare forecast accuracy using MAE, RMSE, and MAPE.
- Incorporate macroeconomic indicators and market indices.
- Explore EGARCH, GJR-GARCH, and ARIMAX models.

## 16. Skills Demonstrated

- Data Cleaning and Preprocessing
- Statistical Analysis
- Financial Data Analysis
- Time Series Forecasting
- Econometric Modeling
- Hypothesis Testing
- Model Selection and Evaluation
- Data Visualization
- Analytical Reporting
- Financial Risk Analysis

## 17. Personal Contribution

**Do Minh Trung**

As a member of the academic project team, I contributed to Chapter 4: Results and Discussion, focusing on stock price forecasting using ARIMA-GARCH models.

My contributions included time series analysis, statistical testing, model development, forecasting, and interpretation of analytical results.

## 18. Disclaimer

This project was developed for academic and educational purposes. The analysis and forecasting results should not be considered professional financial or investment advice.
