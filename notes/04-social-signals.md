# 04. Social-media signals

The idea: coins people are talking about on social media will go up. The evidence is much weaker than the hype.

## What the research says
- In a study of 48 coins, the highest social engagement and more bot posts were associated with **lower** future returns ([PLOS One](https://journals.plos.org/plosone/article?id=10.1371%2Fjournal.pone.0284501)).
- Roughly 8% or more of 40 million crypto posts studied were spam, with heavy bot clustering ([ACM WebSci '24](https://dl.acm.org/doi/fullHtml/10.1145/3614419.3644026)).
- Bot activity rises during pump attempts ([IEEE TCSS](https://doi.org/10.1109/tcss.2021.3059286)).
- Some paid promoters buy through side wallets and sell into followers ([Bubblemaps investigation](https://blog.bubblemaps.io/bubblemaps-investigates-millions-of-dollars-extracted-from-followers/)).

## What I tested
On a small, survivorship-biased sample (about 30 coins, one week, paper trades), adding "enough posts mention the token's contract address" to a
price/volume rule did **not** improve results. A rule requiring *rising* mentions looked slightly worse, which fits "buying into the peak of attention".
The sample was far too small to conclude anything. Result: no evidence of an edge. I now log social data for research only and don't use it to trade.

## If you still use it
- Prefer **quality over count**: unique authors, account age, duplicate-text checks.
- Match by **contract address, not ticker**. Many fake coins reuse popular tickers.
- Treat influencer calls as marketing until proven otherwise.
- Log the signal and test it forward before letting it affect trades.
