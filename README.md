# Stylized Facts and Factor Models of the PHLX Semiconductor Index (^SOX)

Empirical study of the PHLX Semiconductor Index (`^SOX`) over 31 years of daily data (May 1994 – December 2025), in Python.

- **Part I** tests the classic stylized facts of financial returns: stationarity, negative skewness, heavy tails, aggregational Gaussianity, absence of autocorrelation, volatility clustering and leverage effect.
- **Part II** asks whether the sector's premium is an abnormal return or the price of its risk, using the market model (CAPM) and the Fama-French three-factor model.

📄 **[Read the full report (PDF)](report/report.pdf)** · 📓 **[Open the notebook](notebooks/sox_financial_econometrics.ipynb)**

## Key results

| Stylized fact | Verdict | Evidence |
|---|---|---|
| 2. Stationarity | Partially verified | Constant mean and autocovariances not rejected (ADF/KPSS agree); the variance moves between three regimes (49.7%, 27.5%, 38.2% a year) |
| 3. Negative skewness | Not at daily, weakly at monthly frequency | Monthly z = −3.49, but the block-bootstrap CI contains 0 (one-sided p = 5.3%) |
| 4. Heavy tails | Verified | Daily kurtosis 6.39; 30 days beyond 4σ instead of 0.50; Hill index often below 4 |
| 5. Aggregational Gaussianity | Partially verified | Normality only at the annual horizon; shuffling the days restores the i.i.d. speed of convergence |
| 6. No autocorrelation | Largely verified | No lag survives robust tests, but variance ratios show weak mean reversion over 1–4 weeks |
| 7. Volatility clustering | Strongly verified | ARCH-LM = 1165; GJR-GARCH persistence 0.9957 (half-life 162 days) |
| 8. Leverage effect | Verified | Falls weigh about three times more than rises on next-day variance (γ: z = 6.01) |

**Factor models (monthly, June 1994 – December 2025, T = 379).** The average excess return of the SOX is 1.36% a month. With a market beta of 1.62, the CAPM explains about 93% of it, and the remaining alpha (0.10% a month, p = 0.78) is not significantly different from zero. The Fama-French model (s = 0.60, h = −0.58, adjusted R² = 0.631) leaves an alpha of 0.27% a month (p = 0.39). Beta falls from about 2.1 in the dot-com years to about 1.3 afterwards, yet no regime shows a significant alpha.

<p align="center">
  <img src="figures/SF2_vol_252d.png" width="49%" alt="Rolling 252-day volatility">
  <img src="figures/Q2_rolling_beta_alpha.png" width="49%" alt="Rolling 60-month beta and alpha">
</p>

## Methods

Rolling CLT and delta-method confidence bands · HAC regressions · ADF and KPSS unit-root tests · stationary block bootstrap · Bowley skewness · Hill tail index · Student-t MLE · Ljung-Box, Taylor robust and Lo-MacKinlay variance-ratio tests · Monte Carlo simulation · ARCH-LM · GJR-GARCH(1,1) with Student-t errors and news impact curve · OLS factor models with F-tests, HAC errors, rolling windows and sub-period estimates.

## Repository structure

```
.
├── notebooks/
│   └── sox_financial_econometrics.ipynb   # all computations, tables and figures
├── report/
│   ├── report.pdf                         # full write-up
│   └── main.tex                           # LaTeX source of the report
├── data/
│   └── F-F_Research_Data_Factors.csv      # monthly Fama-French factors (Kenneth French)
├── figures/                               # figures used in the report
├── requirements.txt
└── README.md
```

## Reproduce

```bash
git clone https://github.com/<your-username>/sox-financial-econometrics.git
cd sox-financial-econometrics
pip install -r requirements.txt
cd notebooks
jupyter notebook sox_financial_econometrics.ipynb   # then Kernel > Restart & Run All
```

Prices of `^SOX` and `^VIX` are downloaded from Yahoo Finance at run time. The notebook writes its figures to `figures/`. To rebuild the report, compile `report/main.tex` with `pdflatex` from inside `report/` (run it twice for the table of contents).

## Data sources

- Yahoo Finance, via [`yfinance`](https://github.com/ranaroussi/yfinance): daily Adjusted Close of `^SOX` and Close of `^VIX`.
- [Kenneth R. French – Data Library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html): Fama/French 3 Factors, monthly.

## Author

Lucas Petesque. Project carried out for a Financial Econometrics with Python course.
