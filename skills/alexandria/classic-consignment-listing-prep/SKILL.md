---
name: classic-consignment-listing-prep
description: "Use when a consignment specialist at a classic or enthusiast car dealer is preparing an online auction listing. Reads recent sold auctions of the same model, the questions and objections commenters raised on them, similar live auctions, and model history for the write-up, then drafts what the listing must show and a reserve guide."
metadata:
  title: "Classic consignment listing prep"
  category: "automotive"
  source: "https://alexandria.firecrawl.dev/tools/classic-consignment-listing-prep"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/classic-consignment-listing-prep](https://alexandria.firecrawl.dev/tools/classic-consignment-listing-prep). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Classic consignment listing prep

For one consigned car. Cars & Bids auction ids from step 1 carry into comments and similar reads.

## 1. What sold

1. Search @[Cars & Bids · Search auctions](alexandria:carsandbids-com/car-auctions/search_auctions) for the model and years (status sold) and read three to five with @[Cars & Bids · Auction](alexandria:carsandbids-com/car-auctions/auction) for final price, mileage, options and condition notes.

## 2. What buyers asked

2. Read @[Cars & Bids · Auction comments](alexandria:carsandbids-com/car-auctions/auction_comments) on each comparable. List repeat questions (records, rust, original paint, service) and objections that moved price.

## 3. Current competition

3. Read @[Cars & Bids · Similar auctions](alexandria:carsandbids-com/car-auctions/similar_auctions) from the closest comparable to see live listings ending soon.

## 4. The story

4. Read @[Wikipedia · Article](alexandria:wikipedia/articles/lookup) for the model for production years, variants and notable features to get the description right.
5. For cars from 1981 on, decode the VIN with @[NHTSA vPIC · Decode vin](alexandria:vpic-nhtsa-dot-gov/vehicles/decode_vin) to confirm the factory spec claimed.

## Write the listing prep

- **Comps:** sold price, mileage, condition, date.
- **Must show:** photos and documents that answer the repeat questions.
- **Reserve guide:** range from comps, adjusted for mileage and condition.
- **Timing:** avoid ending next to a similar live auction.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
