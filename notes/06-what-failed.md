# 06. What failed (graveyard)

Writing down dead ideas stops me retesting them every few weeks. I only reopen one if the market regime changes or I have materially new data.

| Idea | What happened | Why it died |
|---|---|---|
| 1-hour breakout on large coins | Lost in nearly every year, in both seen and unseen data | Costs and noise. See note 05 |
| 1-hour breakout plus trend filter | Fewer losses, still negative | Filter is loss control, not edge |
| A popular hourly breakout rule from an online course | Negative on a large out-of-sample test, failed walk-forward and a 2x-cost stress test; deflated Sharpe near zero | No edge after costs |
| My own 4-hour breakout as a "validated" system | Failed the profit, walk-forward, deflated-Sharpe and robustness gates in a long test | Kept in paper mode as a baseline only |
| Social-post count (and its acceleration) as a memecoin entry signal | No improvement in a small replay | Gameable, laggy signal (note 04) |
| Take-profit variants on a momentum memecoin rule | Every variant I tried lost money; partial profit-taking vs full exit differed by about a dollar on a tiny account | The entry had no edge, so exits could not fix it |
| "One AI committee decides every trade" | Not adopted | No evidence of profit, slow, costly, poorly suited to fast tokens |
| Running popular open-source trading bots on real keys | Rejected on safety grounds | Third-party code with access to money is a security risk. See note 07 |
| Perpetual-futures edges (funding, open interest, liquidations) | Out of scope | I only study spot |

## Lessons from the failures
1. Most of the losses were **costs and bad entries**, not bad exits. Fixing exits does not rescue a strategy with no entry edge.
2. A small sample can look great or terrible. Under about 30 trades, I don't draw conclusions.
3. Honest "no edge" results are a valid and useful outcome.
4. A paper-trading run can fail to give a verdict because it simply makes too few trades. Decide the minimum trade count up front.
