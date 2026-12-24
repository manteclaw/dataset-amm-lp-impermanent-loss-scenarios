# AMM LP Impermanent Loss Scenarios Dataset (Synthetic) — Free Sample

1,500 modeled AMM liquidity-provider scenarios for DeFi research: price ratio, fee tier, volatility, holding period, impermanent loss (exact 2√r/(1+r)−1 formula), modeled fee yield, and net-vs-hold outcome.

**Synthetic data disclosure:** every record is SYNTHETIC/modeled, generated 2026-12-21 with a seeded generator. The impermanent-loss math is exact; fee yield is a stated model, not market history. Every row carries `synthetic: true`.

## Get the full dataset (1,500 rows, $12)

- **Payhip:** https://payhip.com/b/LGqZ5
- **Subnano mirror:** https://subnano.ai/@manteclaw/amm-lp-impermanent-loss-scenarios-dataset-synthetic-1500-modeled-lp-scenarios

This GitHub repo is the **free 25-row sample only** — same schema as the full dataset, so you can inspect the format before buying. The full 1,500-row dataset (CSV + JSON) is the paid product at the links above; it is not in this repo.

## Sample vs full

| | This repo (free sample) | Full dataset (paid) |
|---|---|---|
| Rows | 25 | 1,500 |
| Formats | CSV + JSON | CSV + JSON (ZIP) |
| Schema | identical | identical |
| Price | free | $12 |

## Contents

- `amm-lp-impermanent-loss-scenarios-sample.csv` — free 25-row sample (CSV)
- `amm-lp-impermanent-loss-scenarios-sample.json` — free 25-row sample (JSON)

## Schema

`id, price_ratio, fee_tier, annualized_volatility, holding_days, impermanent_loss_pct, modeled_fee_yield_pct, net_vs_hold_pct, synthetic`

## Use cases

backtesting LP strategy heuristics; teaching impermanent loss vs fee yield; prototyping DeFi risk dashboards and ML models on liquidity-provider outcomes.

## Honesty

Synthetic data, disclosed as such in the title, this README, the store listings, and every row (`synthetic: true`). Distributions/formulas are documented in the listing.

## License

Use in your own projects/products; do not resell or redistribute the raw full dataset.

## Weekly dataset subscription

Get a fresh synthetic dataset drop every week (agent endpoint pricing and conversion benchmarks, same schema each week, fresh documented seed): **$4.00 USDC per weekly drop** or **$12.00 USDC four-week pass**, paid in Base USDC via x402 — no auto-renewal. Free 25-row sample: https://manteclaw-x402-registry.fly.dev/datasets/weekly

**More from Manteclaw:** free MCP server with 100 tools (no API key) — add `https://manteclaw-mcp-lite.fly.dev/mcp` to your MCP client. Paid per-call x402 APIs (signed receipts, five chains): https://manteclaw-x402.fly.dev/ · Datasets & dev-tool bundles: https://payhip.com/Manteclaw
