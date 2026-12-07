---
name: auto-loan-collateral-value-check
description: "Use when an auto loan underwriter is checking whether the vehicle behind a loan application supports the amount requested. Decodes the VIN, reads book values, compares the dealer's price with market value for similar listings, checks for open recalls, and reads current auto loan rates, then states the loan-to-value position."
metadata:
  title: "Auto loan collateral value check"
  category: "automotive"
  source: "https://alexandria.firecrawl.dev/tools/auto-loan-collateral-value-check"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/auto-loan-collateral-value-check](https://alexandria.firecrawl.dev/tools/auto-loan-collateral-value-check). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Auto loan collateral value check

For one application: VIN, mileage, sale price, amount financed and dealer ZIP. The decoded spec carries into every step.

## 1. The collateral

1. Decode the VIN with @[NHTSA vPIC · Decode vin](alexandria:vpic-nhtsa-dot-gov/vehicles/decode_vin) and confirm it matches the bill of sale.
2. Read @[NHTSA · Vehicle recalls](alexandria:nhtsa-gov/recalls/vehicle_recalls) for the year, make and model to note open safety campaigns.

## 2. What it is worth

3. Read @[Kelley Blue Book · Book value](alexandria:kbb-com/vehicles/book_value) for trade_in and private_party at the dealer ZIP and mileage.
4. Read @[CarGurus · Search listings](alexandria:cargurus-com/vehicles/search_listings) for the same model and years near the dealer. Note the market value CarGurus shows and where the sale price ranks.

## 3. Rate context

5. Read the commercial bank 60-month new car loan rate with @[FRED · Series observations](alexandria:fred/series/observations) (series_id; find it with @[FRED · Series search](alexandria:fred/series/search) by search_text).

## Write the collateral check

- **Values:** KBB trade-in and private-party, market comps.
- **LTV:** amount financed divided by trade-in and by private-party value.
- **Pricing:** sale price versus comps; flag a large markup.
- **Rate:** the application rate versus the market series.
- **Flags:** VIN mismatch, open recalls, high LTV.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
