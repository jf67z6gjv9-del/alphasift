# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-16T20:02:42+00:00 · 203 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 | 12 | 45 | +1.90% | 44% | 0 | – | – |
| cn | 蓝筹收益质量 | 12 | 45 | -0.87% | 47% | 0 | – | – |
| cn | 资金热度 | 12 | 45 | +1.68% | 47% | 0 | – | – |
| cn | 双低选股 | 12 | 45 | +2.96% | 80% | 0 | – | – |
| cn | 低波质量 | 12 | 45 | +1.45% | 58% | 0 | – | – |
| cn | 趋势质量 | 12 | 45 | -0.12% | 49% | 0 | – | – |
| cn | 超跌反转 | 12 | 45 | +1.84% | 64% | 0 | – | – |
| cn | 稳健价值 | 12 | 45 | +1.84% | 67% | 0 | – | – |
| cn | 缩量回踩 | 12 | 45 | +0.14% | 58% | 0 | – | – |
| cn | 放量突破 | 12 | 12 | +1.86% | 58% | 0 | – | – |
| hk | 全球低估值 | 13 | 45 | +1.03% | 60% | 0 | – | – |
| in | 全球低估值 | 13 | 45 | -0.19% | 42% | 0 | – | – |
| jp | 全球低估值 | 11 | 35 | +0.60% | 60% | 0 | – | – |
| kr | 全球低估值 | 11 | 35 | +3.22% | 69% | 0 | – | – |
| tw | 全球低估值 | 11 | 40 | +2.68% | 78% | 0 | – | – |
| us | 全球低估值 | 12 | 35 | -0.97% | 43% | 0 | – | – |
| us | US Momentum Quality | 12 | 35 | +0.18% | 51% | 0 | – | – |

## Latest session

- **asia** finished 2026-12-16T20:01:43+00:00: 10/10 strategies ok (5 skipped)
- **us** finished 2026-12-16T09:55:05+00:00: 0/0 strategies ok (2 skipped)

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
