# 01. Costs and fees

A trade is never free, even when an app shows no fee line.

## What you pay on every trade
- **Network fee.** On Solana, each swap is a transaction with a base fee plus an optional priority tip. It is a fraction of a cent.
- **Pool or exchange fee.** An exchange charges a maker/taker fee. A DEX pool keeps a cut (often 0.25% to 1%), hidden inside the quote.
- **Slippage.** The price moves between your decision and your fill, and big orders on thin pools move it further.
- **Spread / price impact.** On small tokens, buying and then selling right away can lose several percent with no market move at all.

## Why small trades make it worse
A fixed network fee of about $0.004 is 0.004% of a $100 trade but about 0.4% of a $1 trade, per side.
So with tiny position sizes, the fixed fee becomes a major cost. If you size positions for a small account, count it.

## Break-even maths (worked example)
Take a simple rule: take profit at +20%, stop loss at −10%, and about 4% total round-trip cost. A winner nets about +16% and a loser about −14%.
Break-even win rate = 14 / (16 + 14), roughly 47%, and that ignores trailing stops and time exits.
In a small replay I ran on one week of trending coins (about 200 trades, survivorship-biased, with a different exit rule), the win rate was about 35%,
well under that rule set's own break-even of roughly 43%.

Rule of thumb: **before testing any strategy, compute its break-even win rate from your costs.** If it looks implausible, stop there.

## Takeaways
1. Model costs on every fill, and stress test at 2x.
2. Prefer fewer, larger-edge trades over many small ones.
3. Measure costs from real quotes (for example a round trip quote on the swap aggregator), not from a guess.
