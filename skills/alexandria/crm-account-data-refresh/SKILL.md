---
name: crm-account-data-refresh
description: "Use when CRM account records have gone stale. Re-enriches every account by domain, compares new values with what the CRM holds, and lists only the fields that changed."
metadata:
  title: "CRM account data refresh"
  category: "enrichment"
  source: "https://alexandria.firecrawl.dev/tools/crm-account-data-refresh"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/crm-account-data-refresh](https://alexandria.firecrawl.dev/tools/crm-account-data-refresh). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# CRM account data refresh

For an export of CRM accounts (domain, plus the industry, headcount, location and revenue fields the CRM holds).

## Re-enrich

1. Send domains in batches (up to 10 synchronously, or up to 500 per job with `async: true`) to @[Apollo · Bulk company enrichment](alexandria:apollo/companies/bulk-enrich) (domains[]) for headcount, industry, location and technologies.
2. Fill missing or conflicting fields with @[People Data Labs · Company enrichment](alexandria:people-data-labs/company/enrich) (website) and keep its likelihood score.
3. For accounts neither source matches, try @[Data Legion · Company enrichment (base)](alexandria:datalegion/companies/enrich-base) (domain or name).

## Write the change set

- **Changes:** account, field, CRM value, new value, source.
- **Unmatched:** domains no source recognised (often dead or acquired).
- **Do not overwrite:** fields where sources disagree, flagged for review.
- **Sources:** cite every field to the capability and record it came from. Mark what could not be found rather than guessing.
