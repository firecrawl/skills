---
name: territory-assignment
description: "Use when sales operations needs to assign accounts to territories by region and size. Resolves each account's headquarters and headcount and applies your territory rules."
metadata:
  title: "Territory assignment"
  category: "enrichment"
  source: "https://alexandria.firecrawl.dev/tools/territory-assignment"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/territory-assignment](https://alexandria.firecrawl.dev/tools/territory-assignment). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Territory assignment

For an account list (name and domain) and the territory rules (regions, headcount bands, named accounts).

## Resolve

1. Look up headquarters and headcount with @[FullEnrich · Company lookup](alexandria:fullenrich/companies/lookup) (domain).
2. Confirm headcount with @[Apollo · Company enrichment](alexandria:apollo/companies/enrich) (domain) where FullEnrich is missing or disagrees.
3. For accounts still unresolved, use @[People Data Labs · Company enrichment](alexandria:people-data-labs/company/enrich) (website) for location and size.

## Write the assignment

- **Accounts:** company, HQ, headcount, territory, rule applied.
- **Edge cases:** accounts near a band boundary or with conflicting HQs.
- **Unassigned:** accounts no rule covers.
- **Sources:** cite every field to the capability and record it came from. Mark what could not be found rather than guessing.
