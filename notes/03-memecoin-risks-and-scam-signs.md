# 03. Memecoin risks and scam signs

## The base rate is grim
- A compliance-firm report found about 98.6% of tokens launched on one big Solana launchpad (Jan 2024 to Mar 2025) collapsed ([Solidus Labs](https://www.soliduslabs.com/reports/solana-rug-pulls-pump-dumps-crypto-compliance)). The firm sells compliance services.
- Deployer-funded "snipers" were found to profit systematically from fresh launches ([Pine Analytics](https://pineanalytics.substack.com/p/exit-liquidity-machines)).
- A study of nearly 35,000 meme coins found combined manipulation (wash trading, bundled buys, liquidity tricks) widespread, even among top performers ([arXiv 2507.01963](https://arxiv.org/html/2507.01963v2)).
- Profitability of traders on these launchpads swings a lot by month, and published figures count realised profit only and include bots ([CoinGecko research](https://www.coingecko.com/research/publications/pump-fun-traders-are-making-a-comeback)).

Practical reading: if you are buying a coin that is already trending, you are often the exit liquidity for someone who bought earlier.

## Signs worth checking (all readable from public data)
| Sign | Why it matters |
|---|---|
| **Linked-wallet clusters** holding a large share of supply | They can sell together. Some analytics APIs label these "insider networks". |
| **Creator still holds a lot** | The creator can sell into buyers at any time. |
| **Top holders concentrated** | A few wallets can crash the price. Exclude pools and exchange accounts when you measure. |
| **Volume far above liquidity** | Wash trading. Real organic coins rarely trade dozens of times their pool size per day. |
| **Few unique traders, many trades each** | The same wallets are trading back and forth to fake activity. |
| **Buy volume about equal to sell volume, metronome-like timing** | Typical of scripted volume ([Birdeye's wash-trading write-up](https://data.birdeye.so/docs/use-cases/risk-and-integrity/wash-trading-detector)). |
| **Mint or freeze authority still active** | The creator can mint more or freeze your tokens. |
| **No sell route / big sell quote loss** | If a test sell loses a large share to price impact, you may be unable to exit. |
| **Paid promotion** | "Trending" and boosts on aggregators can be bought. |

I wrote a small read-only checker for several of these: [solana-rugcheck-toolkit](https://github.com/lovgolf/solana-rugcheck-toolkit).
It is a heuristic, not a guarantee.

## Stops do not stop rugs
A rug or liquidity pull gaps straight through a stop-loss. One write-up of over a thousand paper trades on a launchpad found most deep
losers exited at the maximum holding time, not at the stop, and that a tight stop made results worse in every tested setting
([Buildrr](https://buildrr.tech/blog/anatomy-of-a-pump-fun-rug); a single blog's data). Another small test went the other way, so I treat the evidence as mixed.
What does help is checking for **danger signs while you hold**: liquidity dropping, the creator selling, or no sell route.

## Age bands
The same Buildrr data suggests very new coins (minutes old) rug far more than coins that survived a day, but older coins have less upside.
Both statements are from one dataset. They are a reason to test age limits, not a rule to copy.

## Chasing pumps
A public test (one person, unverified) found coins already up strongly in the first hour hit 2x more often but had a *worse* average return.
Buying what is already going up feels right and is often late.
