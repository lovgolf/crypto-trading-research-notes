# 07. Reading hype safely

Social feeds are full of "20 GitHub repos that print money", "free trading bot templates", and "$70 to $13,000 overnight" posts.
This is how I vet them.

## Rules
1. **Read, don't run.** Third-party trading code can contain key stealers. Never paste a private key or seed phrase into any tool, and never give a bot withdrawal rights. Read READMEs and code in the browser instead of installing them.
2. **Check what the repo is.** A "hedge fund repo" list often turns out to be well-known libraries, a tutoring prompt, or one of the firm's unrelated open-source tools. A famous owner does not mean a strategy.
3. **Look for proof.** Real results show a track record with costs, trade counts, and drawdown. Screenshots of a profitable week are not proof.
4. **Check the incentive.** Is the poster selling a course, a token, a template pack, or referral links?
5. **Watch for red flags:** installs via `curl | bash`, code that asks for a wallet key, obfuscated code, brand-new accounts, fake star counts, "guaranteed" returns.
6. **Keep ideas, not code.** If a post has one good idea (like logging skipped trades, or capping total risk across correlated positions), write it down, then test it yourself with honest costs.

## What I actually took from a batch of viral posts
- Log skipped trades as well as taken ones, so you can see what your filters cost you.
- Keep hard risk limits in code, never in an AI prompt.
- Use the same strategy code for backtest and paper trading.
- Cap risk across positions that are really the same bet (several memecoins can dump together).
- Identify tokens by contract address, not ticker.
- A short winning streak is not an edge.

Everything else was marketing.
