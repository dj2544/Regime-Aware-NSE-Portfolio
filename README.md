# Regime-Aware Portfolio Construction on NSE Equities

**From statistical diagnostics to a robust, out-of-sample-validated portfolio, built on NIFTY 50 constituents.**

## Research question

Can time-series diagnostics (stationarity, long-memory) be used to identify a market-neutral pairs-trading opportunity and inform a more robust core portfolio, such that the combined strategy holds up on data it has never seen?

## Why this project

Most student portfolio-construction projects run each technique — stationarity tests, cointegration, Monte Carlo, mean-variance optimization — as an isolated demo. This notebook instead chains them into one research pipeline where each phase's output is a real input to the next, and enforces a single discipline throughout: **every parameter is estimated on the training window only and applied unchanged to a held-out test window that is touched exactly once.** No re-fitting, no peeking, no walk-forward — a genuine static backtest, with the honest result (in-sample vs. out-of-sample) reported side by side rather than only the flattering number.

## Pipeline

| Phase | What it does | Feeds into |
|---|---|---|
| 1. Diagnose | ADF/KPSS stationarity tests + a from-scratch Hurst exponent (R/S analysis) on 44 NSE stocks | Confirms modelling assumptions; classifies each asset as mean-reverting, trending, or random-walk-like |
| 2. Exploit | Cross-correlation shortlist → Engle-Granger cointegration (Bonferroni-corrected) → z-score pairs strategy | A market-neutral "satellite" sleeve |
| 3. Construct | Markowitz mean-variance optimization, made robust via block-bootstrap Monte Carlo re-optimization | A diversified "core" long-only sleeve |
| 4. Validate | Combine core + satellite (85/15), score once on the out-of-sample holdout, validate the risk model with VaR/CVaR + a Kupiec proportion-of-failures test | Final performance and risk verdict |

## Data

- **Universe:** all 50 current NIFTY 50 constituents (official Nifty sector classifications), benchmarked against the Nifty 50 index (`^NSEI`).
- **Source:** pulled live via `yfinance` using NSE `.NS` tickers. If live data is unavailable (no internet, rate limits, sandboxed environment), the notebook falls back automatically to a clearly labelled synthetic dataset built from a simple factor model, so every cell still runs end-to-end — look for the `DATA SOURCE` printout in Section 0 to see which mode a given run used.
- **Sample period:** 2015-01-01 to 2026-08-01, split chronologically at 2023-01-01 (~8 years train, ~3.5 years test).
- **Coverage check:** 6 of the 50 requested tickers (`JIOFIN.NS`, `ETERNAL.NS`, `MAXHEALTH.NS`, `HDFCLIFE.NS`, `SBILIFE.NS`, `INDIGO.NS`) are recent IPOs/listings without a full 2015-start history and are dropped by an explicit first-trade-date check, logged by name — rather than silently truncating the whole dataset's start date, which is what a naive `dropna()` would otherwise do. 44 tickers survive.

## Method notes

- **Stationarity & long memory (Phase 1):** ADF and KPSS confirm the standard assumption — price levels are non-stationary, log returns are stationary — which is what makes a later cointegration test on price levels meaningful. The Hurst exponent is implemented from scratch via rescaled-range analysis and validated against three synthetic processes with known theoretical behaviour (white noise, an OU process, an AR(1) process) before being trusted on real data.
- **Pairs trading (Phase 2):** candidate pairs are restricted to same-sector combinations, shortlisted by in-sample correlation (>0.5), then filtered by Engle-Granger cointegration. Because many pairs are tested at once, a Bonferroni-corrected significance threshold is reported alongside the uncorrected one. The hedge ratio and z-score entry/exit/stop levels (±2.0 / ±0.5 / ±3.5) are fit once on the training spread and applied unchanged out-of-sample.
- **Portfolio construction (Phase 3):** a textbook max-Sharpe optimizer is run once on point-estimate inputs, then 300 times on ~1-month block-bootstrap resamples of the training returns (preserving autocorrelation/vol clustering, unlike i.i.d. resampling). The average weight across simulations is used as the "robust" core portfolio, and the spread of weights across resamples makes visible how much of the naive optimizer's conviction in any one name is really just estimation noise.
- **Combination & validation (Phase 4):** core (85%) and satellite (15%) sleeves are combined into one return stream and scored exactly once on the out-of-sample window. Three 1-day 95% VaR estimates (historical, parametric Normal, Monte Carlo) are fit in-sample and backtested against realized out-of-sample breaches with the Kupiec (1995) likelihood-ratio test — the step that turns "a VaR number" into a validated, or falsified, risk model.
- **Risk-free rate:** a time-varying year-by-year proxy for the Indian repo rate (~4.0%–7.75% across 2015–2026) is used instead of one flat constant, since the sample spans both COVID-era easing and higher-rate periods.

## Results (live NSE run, 44-ticker universe)

Numbers below are from a live-data run; re-running the notebook with an active internet connection reproduces (approximately) the same pipeline on the latest data.

**Selected pair:** `HDFCBANK.NS` ↔ `KOTAKBANK.NS` (Engle-Granger p = 0.0006, clears the Bonferroni-corrected threshold). Pairs strategy Sharpe: **0.85 in-sample → 0.29 out-of-sample** — a real, honestly-reported performance decay.

**Out-of-sample performance (2023–2026):**

| Strategy | Ann. Return | Ann. Vol | Sharpe | Max Drawdown |
|---|---|---|---|---|
| Combined (Core 85% + Satellite 15%) | 13.80% | 12.85% | 0.59 | -17.68% |
| Core only (Monte Carlo-robust MVO) | 13.86% | 14.74% | 0.52 | -21.52% |
| Core only (naive point-estimate MVO) | 12.07% | 17.45% | 0.33 | -26.17% |
| Nifty 50 (buy & hold) | 8.88% | 12.74% | 0.21 | -15.77% |
| Equal-weight universe | 18.33% | 13.21% | 0.92 | -16.55% |

Takeaways:
- The Monte Carlo-robust core portfolio beats the naive point-estimate portfolio on every metric out-of-sample (higher Sharpe, lower volatility, shallower drawdown) — the estimation-error problem the Monte Carlo step targets is real and visible in the OOS numbers, not just a theoretical concern.
- Adding the market-neutral pairs sleeve reduces the combined portfolio's volatility and drawdown versus the core alone, at the cost of some upside.
- **The naive equal-weight universe outperforms every constructed strategy out-of-sample on a risk-adjusted basis.** This is reported honestly rather than hidden: over this particular 2023–2026 window, all the added machinery did not beat the simplest possible baseline, which is itself a meaningful finding about how much value the optimizer added in this specific out-of-sample period.

**Risk model validation (Kupiec test, 95% VaR, 882 OOS days, 44.1 expected breaches):**

| VaR method | OOS breaches | Breach rate | Verdict |
|---|---|---|---|
| Historical | 30 | 3.40% | Rejected at 5% |
| Parametric (Normal) | 28 | 3.17% | Rejected at 5% |
| Monte Carlo | 28 | 3.17% | Rejected at 5% |

All three VaR methods are rejected — but in the *under*-breach direction, opposite of the textbook "fat tails make Gaussian VaR too narrow" story. The notebook diagnoses why: in-sample volatility (16.03% annualized, a window that includes the COVID-2020 crash) was materially higher than realized out-of-sample volatility (12.85%), so the fitted VaR band ended up too conservative for the calmer test period rather than too aggressive.

**Transaction cost sensitivity (pairs strategy, 109 OOS position changes):** the pairs strategy's out-of-sample Sharpe erodes from 0.29 (zero cost) to roughly breakeven around 15-20 bps per trade and turns negative beyond that — a reminder that a backtest ignoring transaction costs overstates what is achievable in practice.

## Limitations

- **Survivorship bias:** the universe is today's Nifty 50 constituent list projected backward. Any company delisted or dropped from the index during the sample (e.g. Yes Bank's 2020 collapse) is invisible here. A production study would use a point-in-time constituent list.
- **Transaction costs:** the core sleeve is static buy-and-hold with no OOS rebalancing, so zero transaction costs there is a reasonable simplification; only the pairs sleeve (which does trade) has a cost sensitivity check.
- **Cointegration restricted to same-sector pairs**, with a Bonferroni correction that is conservative; cross-sector pairs and less conservative corrections (e.g. Benjamini-Hochberg) are not explored.
- **Single static train/test split:** every parameter is fit once on 2015–2022 and never re-estimated through 2023–2026. Rolling walk-forward re-estimation would test regime stability directly instead of assuming it holds for 3.5 years.
- **VaR assumes Gaussian returns** for two of the three methods; NSE equities have fatter tails than Normal in general, though in this specific run the miscalibration went the other direction (see Results above).

## Possible extensions

Rolling walk-forward re-estimation of Hurst/cointegration/portfolio weights through the test period; Black-Litterman as an alternative to naive MVO; a Student-t or GARCH-driven Monte Carlo for fatter-tailed VaR; a point-in-time constituent universe to remove survivorship bias; an interactive dashboard on top of the notebook's outputs.

## Running it

Requires Python 3.10+ and:

```
pip install numpy pandas matplotlib seaborn scipy statsmodels arch yfinance PyPortfolioOpt
```

Open `NSE_Portfolio_Project.ipynb` and run all cells top to bottom. An active internet connection is needed to pull live NSE data via `yfinance`; without one, the notebook automatically falls back to a synthetic demo dataset so every cell still executes (clearly labelled — check the `DATA SOURCE` printout in Section 0).

## Stack

`pandas` / `numpy` for data handling · `statsmodels` for ADF, KPSS, and Engle-Granger cointegration · `PyPortfolioOpt` for mean-variance optimization · `scipy.stats` for the parametric VaR and Kupiec test · `matplotlib` / `seaborn` for visualization · `yfinance` for live NSE market data.
