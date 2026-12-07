---
name: agency-new-business-prospects
description: "Use when a marketing or creative agency needs brands to pitch. Finds active advertisers in a vertical, reads their spend and channel mix, and names the marketing leader to approach."
metadata:
  title: "Agency new-business prospects"
  category: "enrichment"
  source: "https://alexandria.firecrawl.dev/tools/agency-new-business-prospects"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/agency-new-business-prospects](https://alexandria.firecrawl.dev/tools/agency-new-business-prospects). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Agency new-business prospects

Given a vertical and region, and the services the agency sells.

## Active advertisers

1. Find advertisers in the vertical with @[Upspring · Find advertisers](alexandria:upspring/advertisers/search) (vertical, geo, min_ads, spend_tier).
2. Read each one's creative strategy with @[Upspring · Advertiser brief](alexandria:upspring/advertisers/brief).

## Where they grow

3. Check channel mix with @[Similarweb · Marketing channel shares](alexandria:similarweb/channels/share) (domain, latest three published months; through the 10th UTC stop two months back) for channels they under-use.
4. Find the marketing leader with @[Apollo · Person search](alexandria:apollo/people/search) (q_organization_domains_list, person_titles such as 'CMO', 'Head of Growth').

## Write the pitch list

- **Brands:** name, domain, active ads, spend tier.
- **Gap:** the under-used channel or tired creative the agency fixes.
- **Contact:** marketing leader and title.
- **Sources:** cite every field to the capability and record it came from. Mark what could not be found rather than guessing.
