# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-02T17:40:49+00:00 · 80 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 | 5 | 5 | +5.23% | 20% | 0 | – | – |
| cn | 蓝筹收益质量 | 5 | 5 | -5.54% | 0% | 0 | – | – |
| cn | 资金热度 | 5 | 5 | +2.71% | 60% | 0 | – | – |
| cn | 双低选股 | 5 | 5 | -1.05% | 40% | 0 | – | – |
| cn | 低波质量 | 5 | 5 | -5.72% | 0% | 0 | – | – |
| cn | 趋势质量 | 5 | 5 | -6.08% | 20% | 0 | – | – |
| cn | 超跌反转 | 5 | 5 | +2.77% | 100% | 0 | – | – |
| cn | 稳健价值 | 5 | 5 | -5.73% | 0% | 0 | – | – |
| cn | 缩量回踩 | 5 | 5 | -6.35% | 0% | 0 | – | – |
| cn | 放量突破 | 5 | 0 | – | – | 0 | – | – |
| hk | 全球低估值 | 5 | 5 | +1.15% | 60% | 0 | – | – |
| in | 全球低估值 | 5 | 0 | – | – | 0 | – | – |
| jp | 全球低估值 | 4 | 0 | – | – | 0 | – | – |
| kr | 全球低估值 | 4 | 0 | – | – | 0 | – | – |
| tw | 全球低估值 | 4 | 0 | – | – | 0 | – | – |
| us | 全球低估值 | 4 | 0 | – | – | 0 | – | – |
| us | US Momentum Quality | 4 | 0 | – | – | 0 | – | – |

## Latest session

- **asia** finished 2026-12-02T08:17:00+00:00: 15/15 strategies ok
- **us** finished 2026-12-02T17:40:38+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
