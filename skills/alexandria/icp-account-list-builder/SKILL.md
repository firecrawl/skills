---
name: icp-account-list-builder
description: "Use when sales needs a fresh target account list matching an ideal customer profile. Searches several company databases, merges duplicates by domain and ranks accounts by fit."
metadata:
  title: "ICP account list builder"
  category: "enrichment"
  source: "https://alexandria.firecrawl.dev/tools/icp-account-list-builder"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/icp-account-list-builder](https://alexandria.firecrawl.dev/tools/icp-account-list-builder). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# ICP account list builder

Given an ideal customer profile: industries, headcount bands, regions and technologies used or not used.

## Search

1. Search @[Apollo · Company search](alexandria:apollo/companies/search) with organization_num_employees_ranges, organization_locations and, where known, currently_using_any_of_technology_uids. Page until results stop matching.
2. Search @[FullEnrich · Company search](alexandria:fullenrich/companies/search) with industries, headcounts, headquarters_locations and technologies for accounts Apollo missed.
3. Run one @[People Data Labs · Company search](alexandria:people-data-labs/company/search) SQL query on industry, size and country as a third net.

## Confirm

4. Merge by domain, then confirm each survivor with @[Data Legion · Company enrichment (base)](alexandria:datalegion/companies/enrich-base) (domain): industry, employee count and headquarters. Drop accounts that contradict the profile.

## Write the account list

- **Accounts:** name, domain, industry, headcount, HQ, technologies, sources that found it.
- **Fit score:** criteria met out of criteria set.
- **Excluded:** accounts dropped and why.
- **Sources:** cite every field to the capability and record it came from. Mark what could not be found rather than guessing.
