# Dynamic Correlation Forecasting with DCC-GARCH and BEKK

## Overview

This project investigates how correlations between financial assets evolve over time using multivariate GARCH models.

Using NVIDIA (NVDA) and the Dow Jones Industrial Average (DJIA), the project compares:

- DCC-GARCH
- BEKK-GARCH

for modelling:

- Time-varying correlations
- Volatility dynamics
- Portfolio risk
- Value-at-Risk forecasting

## Dataset

- NVIDIA (NVDA)
- Dow Jones Industrial Average (DJIA)

Daily adjusted closing prices were transformed into log returns.

## Methods

### Data Analysis

- Stationarity testing
- ACF/PACF analysis
- Volatility clustering analysis

### Models

- DCC-GARCH
- BEKK-GARCH

### Evaluation

- Dynamic correlation comparison
- Out-of-sample forecasting
- VaR backtesting

## Key Findings

- Correlations increase substantially during periods of market stress.
- Dynamic correlation models outperform static correlation assumptions.
- DCC models produced more stable forecasts than alternative specifications.

## Tools

Python, R, Pandas, NumPy, Statsmodels, arch, rugarch, rmgarch
