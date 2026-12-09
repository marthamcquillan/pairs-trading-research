
# Pairs Trading: Statistical Arbitrage and Empirical Financial Analysis

**Martha McQuillan and Brett Makris**  
Fordham University | M.S. in Quantitative Finance  
December 2026

## Overview

This project replicates and extends the distance-based pairs trading strategy introduced by Gatev, Goetzmann, and Rouwenhorst (2006).

Using CRSP daily equity data, we examine the persistence of statistical arbitrage opportunities across historical and modern financial markets, evaluating profitability, market exposure, performance across market regimes, and transaction cost sensitivity.

## Methodology

- Filter the equity universe based on security classifications, trading volume, and data availability.
- Construct normalized price series over a 12-month formation period.
- Select the 20 pairs with the smallest sum of squared differences between normalized price paths.
- Generate trading signals using a two-standard-deviation divergence threshold.
- Close positions upon convergence or at the end of the six-month trading period.
- Implement rolling monthly backtests.
- Estimate market-adjusted alpha using OLS regression with Newey-West standard errors.

## Performance Results

| Metric | Historical (1991–2002) | Modern (2003–2025) |
|---|---:|---:|
| Mean Monthly P&L | 0.59% | 0.31% |
| Annualized Gross P&L | 7.09% | 3.78% |
| Annualized Volatility | 1.95% | 2.74% |
| Sharpe Ratio | 3.63 | 1.38 |
| Positive Months | 86.81% | 74.64% |

Sharpe ratios are calculated using a zero risk-free benchmark.

## Key Findings

- Annualized gross profitability declined by 46.7% between the historical and modern samples.
- The modern strategy generated an estimated annualized market-adjusted alpha of 3.92% (p < 0.001).
- Estimated market beta was -0.0121, indicating limited linear market exposure.
- Strategy profitability varied across market regimes.
- Transaction costs substantially reduced modern strategy profitability.

## Transaction Cost Sensitivity

| Cost per Leg | Annualized P&L | Sharpe Ratio |
|---|---:|---:|
| 0 bps | 3.78% | 1.38 |
| 5 bps | 3.06% | 1.13 |
| 10 bps | 2.34% | 0.87 |
| 15 bps | 1.61% | 0.60 |
| 25 bps | 0.17% | 0.06 |
| 50 bps | -3.44% | -1.31 |

The estimated break-even transaction cost is 26.19 basis points per leg under the modeled cost assumptions.

## Technologies

Python, pandas, NumPy, SciPy, statsmodels, Matplotlib, and Jupyter Notebook.

## Data and Reproducibility

The analysis uses licensed CRSP daily equity data. Raw datasets are not included in this repository.

Authorized users must obtain the following datasets and place them in the notebook directory:

- `crsp_daily_1990_2002.csv`
- `crsp_daily_2002_2025.csv.gz`

Required dependencies:

    pip install numpy pandas scipy statsmodels matplotlib jupyter

Open `pairs_trading_research.ipynb` in Jupyter Notebook.

The notebook contains saved research outputs. The cleaned repository version has not been fully rerun.

## Limitations

- Simplified execution and transaction cost assumptions
- No explicit modeling of short-selling fees or market impact
- Sensitivity to missing observations and liquidity constraints
- Single-factor regression framework for estimating alpha
- Historical performance does not guarantee future profitability

## Reference

Gatev, E., Goetzmann, W. N., & Rouwenhorst, K. G. (2006).
Pairs Trading: Performance of a Relative-Value Arbitrage Rule.
The Review of Financial Studies, 19(3), 797–827.
