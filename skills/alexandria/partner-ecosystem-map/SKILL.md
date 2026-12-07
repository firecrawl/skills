---
name: partner-ecosystem-map
description: "Use when a partnerships team wants to find integration or referral partners. Reads where a seed company's traffic goes, profiles those companies and names their partnerships lead."
metadata:
  title: "Partner ecosystem map"
  category: "enrichment"
  source: "https://alexandria.firecrawl.dev/tools/partner-ecosystem-map"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/partner-ecosystem-map](https://alexandria.firecrawl.dev/tools/partner-ecosystem-map). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Partner ecosystem map

Given your domain or a leading company in your space whose ecosystem you want.

## Who they link to

1. Read outgoing referrals for the seed domain with @[Similarweb · Outgoing referrals](alexandria:similarweb/web/website-referrals/outgoing-referrals) and keep companies, not media sites.

## Profile and reach

2. Profile the companies in one batch with @[Apollo · Bulk company enrichment](alexandria:apollo/companies/bulk-enrich) (domains[]).
3. Find each one's partnerships lead with @[Apollo · Person search](alexandria:apollo/people/search) (person_titles 'Head of Partnerships', 'Alliances').

## Write the partner map

- **Partners:** company, why linked, size, category.
- **Contact:** partnerships lead.
- **Priority:** high, medium or low with the reason.
- **Sources:** cite every field to the capability and record it came from. Mark what could not be found rather than guessing.
