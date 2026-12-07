---
name: fx-headwind-estimate
description: "Use before earnings or a guidance update when an analyst needs the currency translation effect on a multinational's revenue. Splits revenue by geography, applies the quarter's average moves in each relevant currency pair, cross-checks the broad dollar index, and compares with management's FX guidance, producing a per-region translation estimate."
metadata:
  title: "FX headwind estimate"
  category: "finance"
  source: "https://alexandria.firecrawl.dev/tools/fx-headwind-estimate"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/fx-headwind-estimate](https://alexandria.firecrawl.dev/tools/fx-headwind-estimate). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# FX headwind estimate

For one company with material non-US revenue, given ticker and exchange. Regional revenue from step 1 is weighted by the currency moves from step 2.

## 1. Where revenue is earned

1. Read @[Fiscal.ai · Segments and KPIs](alexandria:fiscal-ai/company/segments-and-kpis) (periodType quarterly) for revenue by geography. Map each region to its dominant currency and note any already reported in constant currency.

## 2. How currencies moved

2. For each pair, pull @[XE · Rate history](alexandria:xe-com/exchange-rates/rate_history) (from the local currency, to USD, range 1Y). Average the current quarter and the year-ago quarter and compute the change.
3. Cross-check the broad move with @[FRED · Series observations](alexandria:fred/series/observations) (series_id DTWEXBGS, the nominal broad dollar index, frequency q). If your per-pair math disagrees sharply with it, recheck the region mapping.

## 3. What management expects

4. Get the eventKey from @[Fiscal.ai · IR event resources](alexandria:fiscal-ai/events/ir-events) and read @[Fiscal.ai · Earnings call transcript](alexandria:fiscal-ai/events/transcript) for FX guidance in points of growth, and any hedging programme.

## Write the FX estimate

- **Region table:** region, currency, year-ago revenue, currency change, translation effect in dollars and points of growth.
- **Total:** the sum, against management's guided FX effect.
- **Assumptions:** region-to-currency mapping, hedging ignored or included.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
