---
name: community-bank-acquisition-screen
description: "Use when an FIG banker or a bank's corporate development team is looking for acquisition targets in a state or metro. Screens community banks by size, profitability and capital, maps their deposit share by city against the acquirer's footprint, checks merger history, and pulls recent deal activity, producing a ranked target list."
metadata:
  title: "Community bank acquisition screen"
  category: "finance"
  source: "https://alexandria.firecrawl.dev/tools/community-bank-acquisition-screen"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/community-bank-acquisition-screen](https://alexandria.firecrawl.dev/tools/community-bank-acquisition-screen). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Community bank acquisition screen

For one acquirer bank and one target state. FDIC certificate numbers (cert) from step 1 key every later call.

## 1. The universe

1. List banks with @[FDIC · Institutions](alexandria:banks-data-fdic-gov/bank-data/institutions) (state, active true, filters an asset-size range). Carry cert, name and headquarters city; include the acquirer's own cert.

## 2. Quality

2. For each, read eight quarters of @[FDIC · Financials](alexandria:banks-data-fdic-gov/bank-data/financials) (cert, from two years back, fields such as ASSET, DEP, NETINC, ROA, IDT1CER). Note ROA trend and capital; weak earners with solid capital are classic sellers.

## 3. Fit

3. Read branch deposits with @[FDIC · Deposits](alexandria:banks-data-fdic-gov/bank-data/deposits) (cert, latest year) for each target and for the acquirer. Score overlap by city: in-market deals cut cost, adjacent ones add reach.
4. Read @[FDIC · History](alexandria:banks-data-fdic-gov/bank-data/history) (cert). A bank that has itself absorbed others is likely a consolidator, not a seller; a recent charter change can signal preparation for sale.

## 4. Market for deals

5. Pull announced deals from the last year with @[Benzinga · Mergers and acquisitions](alexandria:benzinga/calendar/mergers-acquisitions) (parameters[date_from], parameters[date_sort] announced) and keep bank deals with stated price.

## Write the target screen

- **Ranked table:** bank, assets, deposits, ROA trend, capital ratio, overlap cities, deposit share in overlap, merger history.
- **Top five:** why each fits, and the likely objection.
- **Deal context:** recent comparable bank deals with price and date.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
