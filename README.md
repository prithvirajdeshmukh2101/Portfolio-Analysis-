Multi-Stock Portfolio Performance & Optimisation (ASX)
A portfolio analysis project on five ASX stocks from different sectors: Commonwealth Bank (CBA), BHP, CSL, WiseTech (WTC) and Santos (STO). It pulls 5 years of daily price data, measures risk and correlation, builds an optimised portfolio using Modern Portfolio Theory, and backtests it against the ASX 200.

Educational project, not investment advice.

Questions it answers

How risky is each stock, and how do they move together?
What mix of these five would have given the best return for the risk taken?
Would that "optimised" mix actually have beaten just buying the index?

What it does

Data — Pulls 5 years of auto-adjusted daily prices for the five tickers (plus the STW ETF as an ASX 200 benchmark) from Yahoo Finance via yfinance, then checks for gaps.
Price history — Plots raw closing prices, growth of $100 normalised to a common start, and a moving-average view (50/200-day).
Risk & return — Computes daily returns, a correlation heatmap, and annualised return, volatility and Sharpe ratio for each stock.
Optimisation — Runs a Monte Carlo simulation of 25,000 random portfolio weightings, scoring each on return, volatility and Sharpe, and identifies the max-Sharpe and minimum-volatility portfolios along the efficient frontier.
Backtest — Compares the optimised mix against an equal-weight portfolio and the ASX 200.
Decision & outlook — Scores each stock KEEP/DROP, runs a $10,000 real-money scenario, and sketches bear/base/bull 1-year price targets.

Key findings

CBA and BHP had the best risk-adjusted returns (Sharpe ~0.52). WiseTech returned a lot but was far too volatile (~47% annual) to score well.
The optimiser concentrated ~91% into CBA + BHP for the max-Sharpe portfolio and largely ignored the higher-volatility names.
In the backtest the optimised portfolio grew $1 → ~$2.02, versus ~$1.40 equal-weight and ~$1.44 for the ASX 200. On $10,000, that's ~$20,200 vs ~$14,000 and ~$14,400.

Caveat
The optimiser chose its weights after seeing the entire 5-year period, so beating the index here is partly hindsight (look-ahead bias). A fairer test would fit the weights on an earlier window and validate them on later, unseen data — the planned next step.
Tech stack
Python · pandas · numpy · matplotlib · seaborn · yfinance
Running it
bashpip install yfinance pandas numpy matplotlib seaborn
jupyter notebook ASX_Portfolio_Analysis.ipynb
Then run the cells top to bottom. The notebook pulls live data, so exact figures shift with the latest 5-year window.
