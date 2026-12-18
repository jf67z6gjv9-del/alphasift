# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-18T16:30:16+00:00 · 237 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 | 14 | 50 | +1.86% | 44% | 0 | – | – |
| cn | 蓝筹收益质量 | 14 | 50 | -0.76% | 48% | 0 | – | – |
| cn | 资金热度 | 14 | 50 | +1.53% | 48% | 0 | – | – |
| cn | 双低选股 | 14 | 50 | +2.80% | 82% | 0 | – | – |
| cn | 低波质量 | 14 | 50 | +1.21% | 54% | 0 | – | – |
| cn | 趋势质量 | 14 | 50 | +0.00% | 50% | 0 | – | – |
| cn | 超跌反转 | 14 | 50 | +1.73% | 62% | 0 | – | – |
| cn | 稳健价值 | 14 | 50 | +2.00% | 68% | 0 | – | – |
| cn | 缩量回踩 | 14 | 50 | +0.12% | 56% | 0 | – | – |
| cn | 放量突破 | 14 | 17 | +0.43% | 41% | 0 | – | – |
| hk | 全球低估值 | 15 | 50 | +1.20% | 64% | 0 | – | – |
| in | 全球低估值 | 15 | 55 | -0.40% | 40% | 0 | – | – |
| jp | 全球低估值 | 13 | 40 | +0.75% | 57% | 0 | – | – |
| kr | 全球低估值 | 13 | 40 | +1.94% | 62% | 0 | – | – |
| tw | 全球低估值 | 13 | 40 | +2.68% | 78% | 0 | – | – |
| us | 全球低估值 | 14 | 45 | -1.48% | 36% | 0 | – | – |
| us | US Momentum Quality | 14 | 45 | +0.05% | 49% | 0 | – | – |

## Latest session

- **asia** finished 2026-12-18T16:28:59+00:00: 15/15 strategies ok
- **us** finished 2026-12-18T01:36:26+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
