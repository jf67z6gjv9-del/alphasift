# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-08T07:47:21+00:00 · 129 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 | 8 | 20 | +6.20% | 60% | 0 | – | – |
| cn | 蓝筹收益质量 | 8 | 20 | -1.85% | 45% | 0 | – | – |
| cn | 资金热度 | 8 | 20 | +6.04% | 55% | 0 | – | – |
| cn | 双低选股 | 8 | 20 | +0.57% | 70% | 0 | – | – |
| cn | 低波质量 | 8 | 20 | -0.54% | 40% | 0 | – | – |
| cn | 趋势质量 | 8 | 20 | -0.43% | 40% | 0 | – | – |
| cn | 超跌反转 | 8 | 20 | +3.23% | 90% | 0 | – | – |
| cn | 稳健价值 | 8 | 20 | -0.08% | 45% | 0 | – | – |
| cn | 缩量回踩 | 8 | 20 | -1.22% | 45% | 0 | – | – |
| cn | 放量突破 | 8 | 2 | -3.20% | 0% | 0 | – | – |
| hk | 全球低估值 | 8 | 15 | +2.78% | 87% | 0 | – | – |
| in | 全球低估值 | 8 | 15 | -0.05% | 53% | 0 | – | – |
| jp | 全球低估值 | 6 | 10 | -2.89% | 20% | 0 | – | – |
| kr | 全球低估值 | 6 | 10 | -1.86% | 30% | 0 | – | – |
| tw | 全球低估值 | 7 | 10 | -3.50% | 10% | 0 | – | – |
| us | 全球低估值 | 7 | 10 | -1.54% | 60% | 0 | – | – |
| us | US Momentum Quality | 7 | 10 | -0.47% | 40% | 0 | – | – |

## Latest session

- **asia** finished 2026-12-08T00:00:04+00:00: 13/13 strategies ok (2 skipped)
- **us** finished 2026-12-08T07:47:11+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
