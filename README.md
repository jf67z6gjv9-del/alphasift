# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-11T11:39:21+00:00 · 159 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 | 9 | 30 | +2.33% | 40% | 0 | – | – |
| cn | 蓝筹收益质量 | 9 | 30 | -1.24% | 50% | 0 | – | – |
| cn | 资金热度 | 9 | 30 | +2.56% | 47% | 0 | – | – |
| cn | 双低选股 | 9 | 30 | +1.30% | 73% | 0 | – | – |
| cn | 低波质量 | 9 | 30 | +1.30% | 57% | 0 | – | – |
| cn | 趋势质量 | 9 | 30 | -1.31% | 37% | 0 | – | – |
| cn | 超跌反转 | 9 | 30 | +2.04% | 80% | 0 | – | – |
| cn | 稳健价值 | 9 | 30 | +1.82% | 63% | 0 | – | – |
| cn | 缩量回踩 | 9 | 30 | -0.30% | 57% | 0 | – | – |
| cn | 放量突破 | 9 | 2 | -3.20% | 0% | 0 | – | – |
| hk | 全球低估值 | 11 | 30 | +1.23% | 67% | 0 | – | – |
| in | 全球低估值 | 11 | 29 | +0.76% | 55% | 0 | – | – |
| jp | 全球低估值 | 9 | 25 | -0.75% | 48% | 0 | – | – |
| kr | 全球低估值 | 9 | 25 | +3.40% | 68% | 0 | – | – |
| tw | 全球低估值 | 9 | 25 | +1.80% | 64% | 0 | – | – |
| us | 全球低估值 | 10 | 25 | -0.74% | 48% | 0 | – | – |
| us | US Momentum Quality | 10 | 25 | +0.31% | 52% | 0 | – | – |

## Latest session

- **asia** finished 2026-12-11T03:47:13+00:00: 5/15 strategies ok
  - cn balanced_alpha: failed stale CN snapshot quote_date 2026-12-10 < 2026-12-11
  - cn blue_chip_income: failed stale CN snapshot quote_date 2026-12-10 < 2026-12-11
  - cn capital_heat: failed stale CN snapshot quote_date 2026-12-10 < 2026-12-11
  - cn dual_low: failed stale CN snapshot quote_date 2026-12-10 < 2026-12-11
  - cn low_volatility_quality: failed stale CN snapshot quote_date 2026-12-10 < 2026-12-11
  - cn momentum_quality: failed stale CN snapshot quote_date 2026-12-10 < 2026-12-11
  - cn oversold_reversal: failed stale CN snapshot quote_date 2026-12-10 < 2026-12-11
  - cn quality_value: failed stale CN snapshot quote_date 2026-12-10 < 2026-12-11
  - cn shrink_pullback: failed stale CN snapshot quote_date 2026-12-10 < 2026-12-11
  - cn volume_breakout: failed stale CN snapshot quote_date 2026-12-10 < 2026-12-11
- **us** finished 2026-12-11T11:39:06+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
