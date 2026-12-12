# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-12T11:54:44+00:00 · 171 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 | 10 | 35 | +2.38% | 46% | 0 | – | – |
| cn | 蓝筹收益质量 | 10 | 35 | -1.04% | 49% | 0 | – | – |
| cn | 资金热度 | 10 | 35 | +2.75% | 49% | 0 | – | – |
| cn | 双低选股 | 10 | 35 | +1.46% | 77% | 0 | – | – |
| cn | 低波质量 | 10 | 35 | +1.32% | 54% | 0 | – | – |
| cn | 趋势质量 | 10 | 35 | -0.74% | 40% | 0 | – | – |
| cn | 超跌反转 | 10 | 35 | +1.70% | 74% | 0 | – | – |
| cn | 稳健价值 | 10 | 35 | +1.85% | 66% | 0 | – | – |
| cn | 缩量回踩 | 10 | 35 | +0.24% | 60% | 0 | – | – |
| cn | 放量突破 | 10 | 3 | -2.37% | 0% | 0 | – | – |
| hk | 全球低估值 | 11 | 30 | +1.23% | 67% | 0 | – | – |
| in | 全球低估值 | 11 | 29 | +0.76% | 55% | 0 | – | – |
| jp | 全球低估值 | 9 | 25 | -0.75% | 48% | 0 | – | – |
| kr | 全球低估值 | 9 | 25 | +3.40% | 68% | 0 | – | – |
| tw | 全球低估值 | 9 | 25 | +1.80% | 64% | 0 | – | – |
| us | 全球低估值 | 11 | 30 | -0.91% | 43% | 0 | – | – |
| us | US Momentum Quality | 11 | 30 | -0.08% | 50% | 0 | – | – |

## Latest session

- **asia** finished 2026-12-12T03:40:21+00:00: 10/10 strategies ok (5 skipped)
- **us** finished 2026-12-12T11:54:22+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
