---
name: earnings-preview-pack
description: "Use before a company reports, in the week ahead of the print, when an equity analyst or portfolio manager needs a one-page preview. Pulls the confirmed date, the KPIs that drive the stock, what management promised last call, where consensus and target changes stand, and options positioning, producing the setup and the three numbers that matter."
metadata:
  title: "Earnings preview pack"
  category: "finance"
  source: "https://alexandria.firecrawl.dev/tools/earnings-preview-pack"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/earnings-preview-pack](https://alexandria.firecrawl.dev/tools/earnings-preview-pack). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Earnings preview pack

For one listed company, given ticker and exchange. The KPIs chosen in step 2 frame every later step.

## 1. When and what

1. Confirm the date with @[Fiscal.ai · Earnings calendar](alexandria:fiscal-ai/events/calendar) (ticker, exchange, startDate today, endDate two weeks out) and its status: confirmed or estimated.
2. Pull eight quarters of @[Fiscal.ai · Segments and KPIs](alexandria:fiscal-ai/company/segments-and-kpis) (periodType quarterly). Pick the three KPIs whose surprises moved the stock most.

## 2. What was promised

3. Find last quarter's eventKey with @[Fiscal.ai · IR event resources](alexandria:fiscal-ai/events/ir-events), then read @[Fiscal.ai · Earnings call transcript](alexandria:fiscal-ai/events/transcript). Quote, with speaker, every guidance line or promise on those three KPIs.

## 3. Where the street is

4. Read @[Benzinga · Consensus ratings](alexandria:benzinga/calendar/consensus-ratings) (parameters[tickers]) for the rating mix, then @[Benzinga · Analyst ratings](alexandria:benzinga/calendar/ratings) (parameters[tickers], parameters[date_from] 30 days back) for target changes heading into the print.
5. Check @[Benzinga · Unusual options activity](alexandria:benzinga/signals/options-activity) (parameters[tickers], parameters[date_from] seven days back): the balance of bullish and bearish sweeps shows which way money is leaning. It carries no order size or premium.

## Write the preview

- **Setup:** date, status, and the one-line debate.
- **KPI table:** last eight quarters, management's promise, and what would count as a beat or miss.
- **Street:** rating mix, recent target moves with firms.
- **Positioning:** options flow direction, and how many bullish and bearish orders are behind it.
- **Three numbers to watch,** and what would surprise.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
