# Portfolio Simulator

[Open the live dashboard](https://jake-da-snake.github.io/portfolio-simulator/)

I built this simulator to see how much the rules for buying and selling stocks matter. If two portfolios pick the same stocks, does buying at 10:05 a.m. work out better than waiting for the close? Does trimming a large position reduce losses when the market falls?

Each of the 18 strategies starts with $100,000 in simulated cash. I track them alongside SPY, which follows the S&P 500, and QQQ, which follows the Nasdaq-100. I want to see which strategies beat those benchmarks over time and how much they lose along the way.

## Where to start

Open **Performance** and compare **2% buy limit above open** with **4% buy limit above open**. Both use the same earnings estimates to pick stocks. If a stock opens at $100 and closes at $103, the 4% rule allows a purchase at the close. The 2% rule skips it.

Select either strategy to see its chart and **Holdings**, including shares, market value, portfolio weight and cash. Open **Trade History** to check which trades went through. You can filter by strategy, ticker or trade direction.

## Reading the results

- **Total return** measures the change since the simulation began. The small charts show the year to date.
- **Max drawdown** is the largest drop from a previous peak. A portfolio that falls from $110,000 to $99,000 has a 10% drawdown.
- **vs QQQ** shows the difference in percentage points. If a strategy gains 8% and QQQ gains 5%, the table shows +3.00.

The simulation began on December 21, 2026. Longer chart ranges show only the history available. Intraday values are estimates and can change when closing prices arrive. The simulation excludes dividends and interest.

This repository hosts the read-only dashboard. The simulation runs separately and publishes updates here. All trades shown are simulated. No real money changes hands.
