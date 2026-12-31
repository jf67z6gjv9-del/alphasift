# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-31T18:04:26+00:00 · 382 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 | 23 | 90 | +1.20% | 43% | 30 | +0.44% | 53% |
| cn | 蓝筹收益质量 | 23 | 90 | +0.50% | 61% | 30 | +3.43% | 80% |
| cn | 资金热度 | 23 | 90 | -0.40% | 42% | 30 | -4.66% | 30% |
| cn | 双低选股 | 23 | 90 | +2.41% | 77% | 30 | +12.72% | 97% |
| cn | 低波质量 | 23 | 90 | +1.19% | 57% | 30 | +4.47% | 70% |
| cn | 趋势质量 | 23 | 90 | -0.23% | 42% | 30 | +1.73% | 50% |
| cn | 超跌反转 | 23 | 90 | +0.52% | 54% | 30 | +7.66% | 77% |
| cn | 稳健价值 | 23 | 90 | +2.15% | 67% | 30 | +5.71% | 83% |
| cn | 缩量回踩 | 23 | 90 | +0.82% | 60% | 30 | +1.52% | 60% |
| cn | 放量突破 | 23 | 48 | +0.37% | 50% | 2 | -14.64% | 0% |
| hk | 全球低估值 | 23 | 85 | +1.79% | 73% | 20 | +4.90% | 85% |
| in | 全球低估值 | 23 | 90 | -0.04% | 47% | 25 | -0.23% | 40% |
| jp | 全球低估值 | 21 | 80 | +1.35% | 64% | 20 | +3.44% | 60% |
| kr | 全球低估值 | 20 | 75 | +1.42% | 60% | 15 | +3.83% | 60% |
| tw | 全球低估值 | 21 | 75 | +2.51% | 76% | 15 | +3.78% | 73% |
| us | 全球低估值 | 22 | 85 | -0.65% | 45% | 15 | +0.59% | 60% |
| us | US Momentum Quality | 22 | 85 | -0.70% | 44% | 15 | +2.72% | 73% |

## Latest session

- **asia** finished 2026-12-31T18:03:17+00:00: 13/13 strategies ok (2 skipped)
- **us** finished 2026-12-31T02:52:00+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
