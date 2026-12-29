# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-29T04:18:22+00:00 · 335 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 | 20 | 75 | +0.81% | 43% | 20 | +4.69% | 75% |
| cn | 蓝筹收益质量 | 20 | 75 | +0.29% | 59% | 20 | +3.38% | 75% |
| cn | 资金热度 | 20 | 75 | +0.08% | 47% | 20 | -5.59% | 25% |
| cn | 双低选股 | 20 | 75 | +2.69% | 79% | 20 | +11.95% | 95% |
| cn | 低波质量 | 20 | 75 | +1.45% | 61% | 20 | +4.48% | 70% |
| cn | 趋势质量 | 20 | 75 | -0.31% | 41% | 20 | +1.65% | 45% |
| cn | 超跌反转 | 20 | 75 | +1.19% | 59% | 20 | +8.66% | 75% |
| cn | 稳健价值 | 20 | 75 | +2.46% | 69% | 20 | +5.47% | 75% |
| cn | 缩量回踩 | 20 | 75 | +0.60% | 57% | 20 | +2.62% | 65% |
| cn | 放量突破 | 20 | 34 | +0.37% | 50% | 2 | -14.64% | 0% |
| hk | 全球低估值 | 20 | 70 | +1.48% | 69% | 10 | +3.17% | 80% |
| in | 全球低估值 | 20 | 70 | -0.31% | 43% | 10 | -0.25% | 40% |
| jp | 全球低估值 | 19 | 65 | +1.04% | 58% | 10 | +2.74% | 50% |
| kr | 全球低估值 | 18 | 60 | +0.79% | 52% | 5 | +6.36% | 60% |
| tw | 全球低估值 | 18 | 60 | +2.12% | 73% | 5 | +1.21% | 60% |
| us | 全球低估值 | 20 | 75 | -0.58% | 47% | 5 | +5.75% | 60% |
| us | US Momentum Quality | 20 | 75 | -0.67% | 44% | 5 | -1.50% | 60% |

## Latest session

- **asia** finished 2026-12-28T21:01:49+00:00: 15/15 strategies ok
- **us** finished 2026-12-29T04:18:04+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
