# U.S. Consumer Sentiment: Time Series Analysis and Forecasting

## Project Overview

This project analyzes historical U.S. consumer sentiment using 
time series analysis to identify trends, seasonality, cycles, 
and changes in consumer confidence. Autoregressive (AR), moving 
average (MA), and autoregressive moving average (ARMA) models 
are evaluated to determine their effectiveness in forecasting 
future consumer sentiment.

## Research Questions

- What trends, seasonal patterns, and cycles exist in U.S. 
  consumer sentiment?
- Which time series model best captures the underlying 
  patterns in consumer sentiment?
- How accurately can historical consumer sentiment predict 
  future consumer confidence?

## Dataset

- **Source:** University of Michigan via Federal Reserve 
  Economic Data (FRED)
- **Variable:** Consumer Sentiment Index (UMCSENT)
- **Frequency:** Monthly
- **Time Period:** January 2000–2026
- **Units:** Index, Q1 1966 = 100
- **Seasonal Adjustment:** Not seasonally adjusted
- **Data Source:** [FRED - Consumer Sentiment](https://fred.stlouisfed.org/series/UMCSENT)

## Tools and Technologies

- R
- RStudio
- R Markdown
- Git and GitHub

### R Packages

- `forecast`
- `tseries`
- `ggplot2`

## Methodology

1. Data preparation and exploratory data analysis
2. Trend, seasonality, and cycle identification
3. Stationarity testing and preprocessing
4. Autocorrelation (ACF) and partial autocorrelation (PACF)
5. Autoregressive (AR) model selection
6. Yule-Walker and maximum likelihood estimation
7. Parameter significance testing
8. Residual diagnostics using the Ljung-Box test
9. Moving average (MA) model selection
10. Autoregressive moving average (ARMA) model selection
11. Forecasting the next 20 months
12. Model comparison and evaluation

## Exploratory Data Analysis

This section examines the original time series, trends, 
seasonality, and stationarity of the consumer sentiment index.

Visualizations and findings will be added as the analysis 
progresses.

## Model Comparison

| Model | AIC | BIC | RMSE | MAE |
|-------|-----|-----|------|-----|
| AR    | TBD | TBD | TBD  | TBD |
| MA    | TBD | TBD | TBD  | TBD |
| ARMA  | TBD | TBD | TBD  | TBD |

## Results and Key Findings

Analysis in progress. Final model estimates, forecasting 
results, and key findings will be added upon completion.

## Business Applications

Understanding and forecasting consumer sentiment can provide 
valuable insights for businesses, economists, and market 
researchers. Potential applications include:

- Strategic business planning
- Consumer demand forecasting
- Market research
- Marketing strategy
- Economic forecasting
- Risk assessment

## Repository Structure

    consumer-sentiment-time-series/
    ├── README.md
    ├── consumer_sentiment.Rmd
    ├── data/
    ├── figures/
    └── presentation/

## How to Run

1. Clone or download this repository.
2. Download the UMCSENT dataset from FRED.
3. Save the dataset as `UMCSENT.csv` in the `data` folder.
4. Open the project in RStudio.
5. Install the required R packages.
6. Open and run `consumer_sentiment.Rmd`.

## Project Status

In Progress

## Author

Tyler Tyson

B.S. Statistics | University of Georgia

## Acknowledgments

Data provided by the University of Michigan through the 
Federal Reserve Economic Data (FRED) database.

This project was developed as part of an Applied Time 
Series Analysis course at the University of Georgia.