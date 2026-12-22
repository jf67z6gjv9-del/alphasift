# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-22T17:41:37+00:00 · 271 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 | 16 | 55 | +1.44% | 42% | 0 | – | – |
| cn | 蓝筹收益质量 | 16 | 55 | -0.64% | 49% | 0 | – | – |
| cn | 资金热度 | 16 | 55 | +1.23% | 47% | 0 | – | – |
| cn | 双低选股 | 16 | 55 | +2.53% | 76% | 0 | – | – |
| cn | 低波质量 | 16 | 55 | +0.95% | 51% | 0 | – | – |
| cn | 趋势质量 | 16 | 55 | -0.11% | 47% | 0 | – | – |
| cn | 超跌反转 | 16 | 55 | +1.55% | 60% | 0 | – | – |
| cn | 稳健价值 | 16 | 55 | +1.85% | 64% | 0 | – | – |
| cn | 缩量回踩 | 16 | 55 | -0.02% | 55% | 0 | – | – |
| cn | 放量突破 | 16 | 18 | +0.60% | 44% | 0 | – | – |
| hk | 全球低估值 | 17 | 55 | +1.40% | 67% | 0 | – | – |
| in | 全球低估值 | 17 | 55 | -0.40% | 40% | 0 | – | – |
| jp | 全球低估值 | 15 | 45 | +0.47% | 53% | 0 | – | – |
| kr | 全球低估值 | 15 | 45 | +0.86% | 56% | 0 | – | – |
| tw | 全球低估值 | 15 | 45 | +2.18% | 71% | 0 | – | – |
| us | 全球低估值 | 16 | 55 | -1.18% | 38% | 0 | – | – |
| us | US Momentum Quality | 16 | 55 | -0.78% | 42% | 0 | – | – |

## Latest session

- **asia** finished 2026-12-22T17:41:00+00:00: 15/15 strategies ok
- **us** finished 2026-12-22T03:24:26+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
