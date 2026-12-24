# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-24T02:50:18+00:00 · 290 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 | 17 | 60 | +1.32% | 42% | 5 | +5.67% | 100% |
| cn | 蓝筹收益质量 | 17 | 60 | -0.27% | 53% | 5 | +0.67% | 60% |
| cn | 资金热度 | 17 | 60 | +1.25% | 50% | 5 | -0.51% | 60% |
| cn | 双低选股 | 17 | 60 | +2.53% | 77% | 5 | +16.95% | 100% |
| cn | 低波质量 | 17 | 60 | +1.01% | 53% | 5 | +2.04% | 60% |
| cn | 趋势质量 | 17 | 60 | -0.13% | 47% | 5 | -1.78% | 40% |
| cn | 超跌反转 | 17 | 60 | +1.38% | 58% | 5 | +13.55% | 80% |
| cn | 稳健价值 | 17 | 60 | +1.77% | 65% | 5 | +0.35% | 60% |
| cn | 缩量回踩 | 17 | 60 | +0.06% | 53% | 5 | +0.60% | 40% |
| cn | 放量突破 | 17 | 19 | +0.85% | 47% | 0 | – | – |
| hk | 全球低估值 | 18 | 55 | +1.40% | 67% | 0 | – | – |
| in | 全球低估值 | 18 | 60 | -0.34% | 40% | 5 | +1.86% | 60% |
| jp | 全球低估值 | 16 | 45 | +0.47% | 53% | 0 | – | – |
| kr | 全球低估值 | 16 | 45 | +0.86% | 56% | 0 | – | – |
| tw | 全球低估值 | 16 | 45 | +2.18% | 71% | 0 | – | – |
| us | 全球低估值 | 18 | 64 | -0.78% | 44% | 0 | – | – |
| us | US Momentum Quality | 18 | 65 | -0.64% | 43% | 0 | – | – |

## Latest session

- **asia** finished 2026-12-23T17:31:30+00:00: 15/15 strategies ok
- **us** finished 2026-12-24T02:50:02+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
