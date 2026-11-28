# 05. Trend following and timeframes

Trend following is one of the few approaches with decent published evidence, but mostly on slow timeframes.

## What I found
- **Hourly breakouts get eaten by costs and noise.** One public experiment on hourly BTC breakouts made 274 trades vs 13 on daily bars over five years, with a profit factor of 0.32 at 0.6% fees ([Keel Trading](https://keeltrading.com/en/docs/experiment-hourly-backtest/)).
- **Slower can work.** A daily, multi-lookback breakout ensemble with volatility targeting reported a net Sharpe of about 1.58 on BTC over a long period after 10 bp costs ([Zarattini, Pagani, Barbon, SSRN 5209907](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5209907)). Academic results use specific periods and assumptions, and BTC's history is unusually good for trend following. Don't assume it carries over.
- **A 200-day trend filter** roughly halves drawdown in several backtests but does not usually beat buy and hold. It's risk control, not a source of extra profit.
- **Token unlocks.** Large analyses of thousands of unlock events found negative price pressure for most, starting about a month before and fading after ([Keyrock](https://keyrock.com/from-locked-to-liquidity-what-16000-token-unlocks-teach-us/)). Worth checking for altcoins.

## What my own tests showed
On a set of liquid large-cap coins, using public candles and realistic costs:
- 1-hour breakout rules lost in nearly every year tested.
- 4-hour bars were clearly better than 1-hour, and were slightly positive on older data the rules were not designed on.
- Every version still lost over the most recent two years, a period when buy-and-hold also fell.
- A regime filter cut trades by more than half and reduced the damage on 1-hour bars, but did not turn losses into profits.

## Takeaways
1. Fewer trades on slower bars means costs matter less.
2. A trend strategy that is only invested part of the time will lag buy-and-hold in a rising market by design. Judge it against the right benchmark.
3. Regime filters are loss control, not alpha.
4. Check results year by year. One good year proves little.
