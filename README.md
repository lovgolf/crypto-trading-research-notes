![banner](assets/banner.png)

# crypto-trading-research-notes

![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)

Plain-language notes from my study of algorithmic crypto trading, including **what failed**. I'm a student exploring
the topic with paper trading (simulated money) and offline backtests. These are learning notes, not trading advice.

I wrote this because most public material on trading bots is marketing or survivorship bias. The most useful sources I found
were people publishing negative results, so I try to do the same.

## Contents

| Note | What's in it |
|---|---|
| [01 Costs and fees](notes/01-costs-and-fees.md) | Why a trade is never free, and why small trade sizes make costs worse |
| [02 Backtesting pitfalls](notes/02-backtesting-pitfalls.md) | How backtests flatter you, and a checklist to be harder on yourself |
| [03 Memecoin risks and scam signs](notes/03-memecoin-risks-and-scam-signs.md) | Rug pulls, wash trading, linked wallets, and what data shows them |
| [04 Social-media signals](notes/04-social-signals.md) | Why post counts are a weak, gameable signal |
| [05 Trend following and timeframes](notes/05-trend-following-and-timeframes.md) | What held up (a little) and what didn't |
| [06 What failed](notes/06-what-failed.md) | A graveyard of ideas I tested or rejected, with the reason |
| [07 Reading hype](notes/07-reading-hype.md) | How I vet viral "free bot / 20 GitHub repos / 100x" posts safely |

Related small projects (all open source, all paper-only):
[solana-rugcheck-toolkit](https://github.com/lovgolf/solana-rugcheck-toolkit),
[honest-crypto-backtester](https://github.com/lovgolf/honest-crypto-backtester),
[paper-trading-bot-template](https://github.com/lovgolf/paper-trading-bot-template).

## How the notes are written

- Claims come with a source where one exists. Sources that sell a product, or are one person's unverified work, are labelled.
- Numbers from my own experiments are small samples and are marked as such.
- I deliberately leave out the exact parameters and results of my own paper-trading setups. The lessons matter more, and
  copying someone's settings is a bad way to learn.

## Limits

- These are learning notes from one person, not peer-reviewed research.
- Numbers come from small samples and public sources, and can be out of date. Check the source before relying on any of them.
- There is no code to run here. For code, see the tools linked below.

## Disclaimer

**Not financial advice.** Nothing here is a recommendation to buy or sell anything, and no profit is promised or implied.
Most memecoin traders and most trading bots lose money. If you trade, only risk money you can afford to lose.

## More free tools

Read-only research tools from the same author. None of them trade, sign or need a wallet.

- [solana-token-safety-check](https://github.com/lovgolf/solana-token-safety-check): mint/freeze authority, transfer fee, LP locked %, top holders for any Solana token
- [liquidity-volume-check](https://github.com/lovgolf/liquidity-volume-check): 24h volume vs pool liquidity, with a wash-volume warning
- [trading-repo-safety-scanner](https://github.com/lovgolf/trading-repo-safety-scanner): scan a "free trading bot" repo for key-stealing code before you run it
- [backtest-fee-reality-check](https://github.com/lovgolf/backtest-fee-reality-check): see how fees and slippage turn a "winning" backtest into a loser
- [lookahead-bias-checker](https://github.com/lovgolf/lookahead-bias-checker): find backtests that secretly use tomorrow's price
- [awesome-solana-token-safety](https://github.com/lovgolf/awesome-solana-token-safety): free checks to run before buying a Solana token, and their limits
- [solana-copytrade-wallet-grader](https://github.com/lovgolf/solana-copytrade-wallet-grader): grade whether copying a Solana wallet would still pay when you arrive late
- [solana-rugcheck-toolkit](https://github.com/lovgolf/solana-rugcheck-toolkit) · [honest-crypto-backtester](https://github.com/lovgolf/honest-crypto-backtester) · [paper-trading-bot-template](https://github.com/lovgolf/paper-trading-bot-template)

## License

MIT, see [LICENSE](LICENSE).
