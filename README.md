# STI Risk Lens

### Is the STI the best place for a young investor to start? Testing Singapore's benchmark against DIY portfolios.

Many young Singaporeans start investing by buying the Straits Times Index (STI) because it feels like the "safe, diversified" choice. This project tests that assumption with 5 years of data (Dec 2021 – Nov 2026). It builds DIY portfolios from the same 30 STI stocks using only past data, then checks how they perform on later data they never saw.

> **Not financial advice.** This is a learning project. Past performance does not guarantee future returns.

---

## Key findings

**1. A minimum-variance portfolio beat the STI out of sample, at the same level of risk.**
It was built using only training data, held through the test period, and had the best risk-adjusted return in every test:

| Test period starts | STI Sharpe | Min-variance Sharpe | STI volatility | Min-variance volatility |
|---|---|---|---|---|
| Jan 2024 | 1.13 | **1.79** | 12.2% | 12.1% |
| Jul 2024 | 1.26 | **1.91** | 12.7% | 12.5% |
| Jan 2025 | 1.04 | **1.50** | 13.0% | 12.3% |

**2. The "optimal" Max-Sharpe portfolio was a case of overfitting.**
Max-Sharpe had a Sharpe ratio of 2.33 in training, but fell to 1.28 in testing. It was the only strategy that got worse, even though the market improved. It had simply concentrated in stocks that had already gone up (Keppel, Yangzijiang, Sembcorp, OCBC). This suggests that picking stocks because they did well recently is overfitting to the past, not an investment strategy.

**3. More diversification isn't automatically better.**
Splitting money equally across all 30 stocks trailed the STI in every test. Equal weighting puts as much money into weak REITs as into strong banks. This shows that how you diversify matters more than how many stocks you own.

**4. Buying the STI mostly means buying three banks.**
DBS, OCBC and UOB are almost 60% of the index. That worked well in 2022–2026, when higher interest rates helped banks (DBS and OCBC returned about 25% a year). This shows that the STI is less diversified than it looks. Its recent strength came largely from one sector benefiting from one interest-rate cycle.

![Out-of-sample test](charts/portfolio_test.png)

---

## Method

### 1. Data
- **Stock prices:** daily prices for the 30 STI constituents and the STI index from Yahoo Finance (`yfinance`), adjusted for dividends and splits. Constituents and index weights are from FTSE Russell's STI weight file (as at 30 Sep 2026).
- **Risk-free rate:** 130 six-month Singapore T-bill auctions from MAS (Dec 2021 – Nov 2026). The average cut-off yield was **3.16%** for training and **1.82%** for testing.

### 2. Data cleaning
- **Mapletree Industrial Trust** failed silently in the bulk download (all values missing) and was re-downloaded separately.
- **Thai Beverage**'s dividend-adjusted prices contained errors: fake one-day jumps of +116% and +172% around its February and May dividend dates. I found these by screening for daily moves above 25% and replaced them with unadjusted prices.
- **23 Nov 2026** was missing for all stocks and was dropped.

### 3. Storage and analysis in SQL
Prices are stored in a **SQLite** database. Returns, volatility and drawdowns are calculated in SQL using window functions (`LAG`, `FIRST_VALUE` / `LAST_VALUE`, running `MAX() OVER`), and the results were checked against pandas.

### 4. Risk vs return
Annualised return, annualised volatility and maximum drawdown for every stock, grouped by sector.

![Risk vs return](charts/risk_vs_return.png)

### 5. Portfolio test (train → test)
1. Estimate expected returns (μ) and the covariance matrix (Σ) from the **training period only**.
2. Build three DIY portfolios (long-only, max 20% per stock):
   - **Equal-weight:** 1/30 in each stock
   - **Min-variance:** minimise $\sqrt{w^\top \Sigma w}$
   - **Max-Sharpe:** maximise $(w^\top \mu - r_f) / \sqrt{w^\top \Sigma w}$
3. **Buy and hold** each portfolio through the test period, with no refitting, and compare it with the STI.

Optimisation uses `scipy.optimize.minimize` (SLSQP). The 20% cap keeps portfolios realistic for an individual investor. Without it, the optimiser concentrates heavily in 2–3 stocks.

![Portfolio weights](charts/portfolio_weights.png)

### 6. Robustness check
The whole test was rerun with three different train/test split dates (Jan 2024, Jul 2024, Jan 2025). Min-variance had the best test Sharpe ratio in all three.

---

## Limitations

- **Survivorship bias:** the DIY portfolios can only choose from *today's* 30 STI members, the companies that survived. The real STI held companies that later dropped out, which gives the DIY portfolios a built-in advantage and could explain part of the gap.
- **Overlapping test periods:** all three robustness tests include 2025–2026, so they are not fully independent. All of them also fall in a mostly rising market.
- **No trading costs:** buying 10–30 stocks individually costs more in brokerage fees than one STI ETF.
- **Simplifications:** a single average risk-free rate per period; buy-and-hold with no rebalancing.
- **Data notes:** Thai Beverage uses unadjusted prices, so its dividends are excluded. Jardine Matheson, Hongkong Land and DFI Retail trade in USD; the rest trade in SGD.

---

## Project structure

```
STI-risk/
├── code/
│   ├── 01_data_pull.ipynb       # download prices, quality checks, cleaning
│   ├── 02_sql_setup.ipynb       # build the SQLite database, SQL basics
│   ├── 03_risk_return.ipynb     # returns, volatility, drawdowns in SQL + risk/return chart
│   └── 04_portfolio_test.ipynb  # portfolio optimisation, train/test, robustness check
├── data/
│   ├── prices_raw.csv
│   ├── tickers.csv
│   ├── tbill_6m_auctions.csv
│   ├── risk_return_summary.csv
│   └── sti.db                   # SQLite database
├── charts/
└── README.md
```

## How to run

```bash
pip install pandas numpy matplotlib scipy yfinance
```
Run the notebooks in `code/` in order (01 → 04).

## Tools and skills

**Python** (pandas, NumPy, SciPy, matplotlib) · **SQL** (SQLite, window functions, joins, aggregations) · **Finance** (Sharpe ratio, mean-variance optimisation, portfolio risk) · **Statistics** (train/test validation, covariance, overfitting) · **Data cleaning** (outlier detection, source validation)
