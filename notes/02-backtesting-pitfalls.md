# 02. Backtesting pitfalls

A backtest is a story told by past data. These are the ways the story gets too good.

## Pitfalls
1. **Filling at the signal candle's close.** You only know the close after it happens. Fill at the next open at the earliest.
2. **Treating a candle's high or low as a fill.** A candle shows price *touched* a level, not that your order was filled there.
3. **Stops that fill at the stop price.** In a gap or a rug, you are filled far below it.
4. **Same-candle ambiguity.** If a candle covers both your stop and your target, assume the stop came first.
5. **Zero or optimistic costs.** See note 01.
6. **Look-ahead bugs.** An indicator that quietly uses the current or a future bar. Test by recomputing signals on truncated data: they must not change.
7. **Overfitting.** Try enough settings and one looks great by luck. In one public test, the best of 2,196 rules made +1,354% per trade in sample and about −57% on holdout; a permutation test gave p = 0.88 (a single person's unverified work, but it matches the textbook problem).
8. **Survivorship bias.** Testing only on coins that still exist, or that were on a trending list *because* they pumped.
9. **Too few trades.** Under about 30 trades, treat results as noise.
10. **Regime dependence.** A strategy that works in one market can fail in the next. Check each year, not just the total.

## A stricter checklist (gates I use before believing a result)
- Positive after realistic costs on data the strategy was **not** designed on.
- Still positive at 2x costs.
- Positive in most walk-forward windows (choose settings on one window, score on the next).
- Not a cliff: neighbouring parameter values should also work, not just the single best one.
- Still positive after removing the 2 best trades.
- Deflated Sharpe ratio or a similar multiple-testing correction, given how many variants were tried. (See Bailey and Lopez de Prado on the probability of backtest overfitting and the deflated Sharpe ratio.)
- A look-ahead check passes.
- Then **paper trade forward** before risking real money, and expect live results to be worse. In one YouTube channel's sample of 87 automated systems, 80% earned less live than in their backtest (a median decay of about 32%). That is one channel's sample, so treat it as indicative only.

## Write the rule down first
Write the strategy and thresholds down *before* running the test, and log every variant you try. It stops you from quietly
tuning until the answer looks good. My open-source [honest-crypto-backtester](https://github.com/lovgolf/honest-crypto-backtester)
implements the fill rules above.
