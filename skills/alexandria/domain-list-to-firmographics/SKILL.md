---
name: domain-list-to-firmographics
description: "Use when someone hands over a bare list of domains and needs a clean table of company facts. Enriches every domain, reconciles disagreements between sources and flags dead domains."
metadata:
  title: "Domain list to firmographics"
  category: "enrichment"
  source: "https://alexandria.firecrawl.dev/tools/domain-list-to-firmographics"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/domain-list-to-firmographics](https://alexandria.firecrawl.dev/tools/domain-list-to-firmographics). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Domain list to firmographics

For a list of domains, in any format.

## Normalise

1. Lowercase, strip protocols and paths, and remove duplicates.

## Enrich

2. Enrich in batches (up to 10 synchronously, or up to 500 per job with `async: true`) with @[Apollo · Bulk company enrichment](alexandria:apollo/companies/bulk-enrich) (domains[]).
3. Fill gaps with @[People Data Labs · Company enrichment](alexandria:people-data-labs/company/enrich) (website).
4. For domains still unmatched, try @[Data Legion · Company enrichment (base)](alexandria:datalegion/companies/enrich-base) (domain).

## Write the table

- **Columns:** domain, name, industry, headcount, HQ city and country, founded year, source.
- **Conflicts:** fields where sources disagree, both values shown.
- **Unmatched:** domains no source knows.
- **Sources:** cite every field to the capability and record it came from. Mark what could not be found rather than guessing.
