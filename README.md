# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-31T02:52:25+00:00 · 369 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 | 22 | 85 | +1.44% | 46% | 25 | +2.94% | 64% |
| cn | 蓝筹收益质量 | 22 | 85 | +0.53% | 62% | 25 | +3.55% | 80% |
| cn | 资金热度 | 22 | 85 | -0.21% | 45% | 25 | -5.77% | 28% |
| cn | 双低选股 | 22 | 85 | +2.49% | 78% | 25 | +12.38% | 96% |
| cn | 低波质量 | 22 | 85 | +1.34% | 59% | 25 | +4.72% | 72% |
| cn | 趋势质量 | 22 | 85 | -0.23% | 42% | 25 | +1.38% | 48% |
| cn | 超跌反转 | 22 | 85 | +0.92% | 55% | 25 | +8.69% | 80% |
| cn | 稳健价值 | 22 | 85 | +2.27% | 68% | 25 | +5.90% | 80% |
| cn | 缩量回踩 | 22 | 85 | +0.82% | 59% | 25 | +2.07% | 64% |
| cn | 放量突破 | 22 | 43 | +0.93% | 53% | 2 | -14.64% | 0% |
| hk | 全球低估值 | 22 | 80 | +1.60% | 71% | 20 | +4.90% | 85% |
| in | 全球低估值 | 22 | 85 | -0.09% | 46% | 20 | -0.24% | 40% |
| jp | 全球低估值 | 21 | 75 | +1.38% | 64% | 15 | +3.66% | 53% |
| kr | 全球低估值 | 20 | 70 | +1.37% | 59% | 15 | +3.83% | 60% |
| tw | 全球低估值 | 20 | 70 | +2.45% | 76% | 15 | +3.78% | 73% |
| us | 全球低估值 | 22 | 85 | -0.65% | 45% | 15 | +0.59% | 60% |
| us | US Momentum Quality | 22 | 85 | -0.70% | 44% | 15 | +2.72% | 73% |

## Latest session

- **asia** finished 2026-12-30T17:56:07+00:00: 15/15 strategies ok
- **us** finished 2026-12-31T02:52:00+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
