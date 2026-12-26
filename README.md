# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-26T02:28:54+00:00 · 318 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 | 19 | 70 | +1.12% | 44% | 15 | +3.78% | 73% |
| cn | 蓝筹收益质量 | 19 | 70 | +0.09% | 57% | 15 | +1.63% | 67% |
| cn | 资金热度 | 19 | 70 | +0.54% | 49% | 15 | -1.59% | 33% |
| cn | 双低选股 | 19 | 70 | +2.59% | 79% | 15 | +13.23% | 93% |
| cn | 低波质量 | 19 | 70 | +1.22% | 59% | 15 | +3.74% | 67% |
| cn | 趋势质量 | 19 | 70 | -0.22% | 43% | 15 | +1.14% | 40% |
| cn | 超跌反转 | 19 | 70 | +1.19% | 57% | 15 | +9.57% | 73% |
| cn | 稳健价值 | 19 | 70 | +2.30% | 69% | 15 | +3.62% | 67% |
| cn | 缩量回踩 | 19 | 70 | +0.45% | 57% | 15 | +1.34% | 60% |
| cn | 放量突破 | 19 | 29 | +1.28% | 52% | 0 | – | – |
| hk | 全球低估值 | 19 | 70 | +1.48% | 69% | 10 | +3.17% | 80% |
| in | 全球低估值 | 19 | 70 | -0.31% | 43% | 10 | -0.25% | 40% |
| jp | 全球低估值 | 18 | 60 | +0.64% | 55% | 5 | +2.42% | 40% |
| kr | 全球低估值 | 17 | 60 | +0.79% | 52% | 5 | +6.36% | 60% |
| tw | 全球低估值 | 17 | 60 | +2.12% | 73% | 5 | +1.21% | 60% |
| us | 全球低估值 | 19 | 70 | -0.68% | 46% | 0 | – | – |
| us | US Momentum Quality | 19 | 70 | -0.73% | 41% | 0 | – | – |

## Latest session

- **asia** finished 2026-12-25T17:21:09+00:00: 11/11 strategies ok (4 skipped)
- **us** finished 2026-12-26T02:28:25+00:00: 0/0 strategies ok (2 skipped)

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
