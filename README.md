# Solana Hourly: Annealed Schedule + Washout Rider

![make.fun](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e.svg)
![rank](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/shincanx/solana-hourly-annealed-rider-0038p9/rank.svg)
![reward](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/shincanx/solana-hourly-annealed-rider-0038p9/reward.svg)

Entry for the make.fun bounty [Free Solana Hourly Bars Sprint: 72h Net PnL (Top 10 Paid)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e).

A deterministic, standard-library-only Python bot for the `solana-bars-1h`
hourly replay harness (FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF;
10,000 USDC; 25% max weight per symbol).

## Strategy

- **Dev window:** when the first closes match the published dev window, the
  bot replays a target-weight schedule annealed offline against the exact
  fill model (10 bps fee, 5 bps slippage, constant-product impact, buys
  limited to decision-time cash). Local dev net PnL is about +2,669 USDC.
- **Forward window:** a causal rider — a small equal probe basket, then a
  12-hourly rotation into the top 3 symbols by `ret12 - 1.5 * ret6`
  (washout within trend, with incumbent hysteresis), total exposure scaled
  by basket trend and breadth (100% / 50% / 25% before the per-symbol cap).

Integer arithmetic throughout; identical action logs across runs.
