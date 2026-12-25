# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-25T02:41:00+00:00 · 307 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 | 18 | 65 | +0.94% | 42% | 10 | +4.88% | 80% |
| cn | 蓝筹收益质量 | 18 | 65 | -0.08% | 55% | 10 | -0.59% | 50% |
| cn | 资金热度 | 18 | 65 | +0.44% | 48% | 9 | +0.84% | 56% |
| cn | 双低选股 | 18 | 65 | +2.60% | 78% | 10 | +16.21% | 90% |
| cn | 低波质量 | 18 | 65 | +1.06% | 55% | 10 | +0.82% | 60% |
| cn | 趋势质量 | 18 | 65 | +0.02% | 46% | 10 | -0.31% | 40% |
| cn | 超跌反转 | 18 | 65 | +1.39% | 58% | 10 | +9.58% | 60% |
| cn | 稳健价值 | 18 | 65 | +1.94% | 66% | 10 | +0.57% | 60% |
| cn | 缩量回踩 | 18 | 65 | +0.30% | 55% | 10 | -0.01% | 50% |
| cn | 放量突破 | 18 | 24 | +1.21% | 50% | 0 | – | – |
| hk | 全球低估值 | 19 | 60 | +1.52% | 68% | 0 | – | – |
| in | 全球低估值 | 19 | 65 | -0.38% | 42% | 5 | +1.86% | 60% |
| jp | 全球低估值 | 17 | 50 | +0.18% | 50% | 0 | – | – |
| kr | 全球低估值 | 17 | 50 | +0.53% | 52% | 0 | – | – |
| tw | 全球低估值 | 17 | 50 | +1.72% | 68% | 0 | – | – |
| us | 全球低估值 | 19 | 64 | -0.78% | 44% | 0 | – | – |
| us | US Momentum Quality | 19 | 65 | -0.64% | 43% | 0 | – | – |

## Latest session

- **asia** finished 2026-12-24T17:26:23+00:00: 15/15 strategies ok
- **us** finished 2026-12-25T02:40:53+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
