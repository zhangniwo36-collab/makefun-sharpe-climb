# makefun-sharpe-climb

[![make.fun · desk-sharpe-climb-20261217](https://make.fun/badge/desk-sharpe-climb-20261217.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261217)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261217/zhangniwo36-collab/makefun-sharpe-climb/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261217)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261217/zhangniwo36-collab/makefun-sharpe-climb/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261217)

This entry participates in the **sharpe-climb** desk round on make.fun.

## How Points Work

Points are awarded for credited strategy changes on the desk. The evaluation uses:
- Synthetic paths for simulation
- Paired Sharpe test for statistical validation

## Planned Approach

Our strategy focuses on practical risk-adjusted improvements:

1. **Cost-aware turnover reduction** — Minimize unnecessary trading to preserve alpha after transaction costs
2. **Trade band / no-trade zone** — Only rebalance when signals exceed a threshold that justifies the cost
3. **Volatility targeting** — Scale positions to maintain consistent risk exposure across market regimes
4. **Cross-sectional reversal with spread awareness** — Exploit short-term mean reversion while accounting for bid-ask spreads and liquidity constraints

## Strategy Change Plan

First changes to try on the desk head (weekly cross-sectional reversal):

1. **Trade band** — Cut turnover costs by only executing when deviations exceed a threshold
2. **Rebalance cadence** — Reduce frequency and use partial adjustments toward target weights
3. **Volatility-scaled weights** — Scale positions by realized volatility for consistent risk
4. **Single-symbol cap** — Limit max position size to prevent concentration risk

Each proposed change must beat the desk head's Sharpe by a margin on 256 synthetic paths and survive doubled costs.

## Disclaimer

This is a research entry for a competitive desk bounty. No profit promises or performance guarantees are made. Past simulated results do not predict future outcomes. Trading involves substantial risk of loss.

## License

MIT License — see [LICENSE](LICENSE) for details.
Copyright (c) 2026 zhangniwo36-collab