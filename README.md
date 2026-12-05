# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-05T03:43:01+00:00 · 114 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 | 7 | 15 | +6.32% | 53% | 0 | – | – |
| cn | 蓝筹收益质量 | 7 | 15 | -3.68% | 27% | 0 | – | – |
| cn | 资金热度 | 7 | 15 | +9.56% | 73% | 0 | – | – |
| cn | 双低选股 | 7 | 15 | +0.05% | 60% | 0 | – | – |
| cn | 低波质量 | 7 | 15 | -2.22% | 33% | 0 | – | – |
| cn | 趋势质量 | 7 | 15 | -0.63% | 33% | 0 | – | – |
| cn | 超跌反转 | 7 | 15 | +3.04% | 87% | 0 | – | – |
| cn | 稳健价值 | 7 | 15 | -2.60% | 27% | 0 | – | – |
| cn | 缩量回踩 | 7 | 15 | -3.74% | 27% | 0 | – | – |
| cn | 放量突破 | 7 | 0 | – | – | 0 | – | – |
| hk | 全球低估值 | 7 | 10 | +2.38% | 80% | 0 | – | – |
| in | 全球低估值 | 7 | 10 | -0.13% | 60% | 0 | – | – |
| jp | 全球低估值 | 6 | 5 | -3.25% | 20% | 0 | – | – |
| kr | 全球低估值 | 6 | 5 | -2.81% | 40% | 0 | – | – |
| tw | 全球低估值 | 6 | 5 | -4.85% | 0% | 0 | – | – |
| us | 全球低估值 | 6 | 5 | -1.20% | 60% | 0 | – | – |
| us | US Momentum Quality | 6 | 5 | -2.86% | 20% | 0 | – | – |

## Latest session

- **asia** finished 2026-12-04T19:23:16+00:00: 0/0 strategies ok (15 skipped)
- **us** finished 2026-12-05T03:42:51+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
