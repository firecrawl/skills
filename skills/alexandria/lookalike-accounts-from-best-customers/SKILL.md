---
name: lookalike-accounts-from-best-customers
description: "Use when a team wants more accounts like its best customers. Profiles the seed customers, extracts their shared traits, and searches for companies that share them but are not yet customers."
metadata:
  title: "Lookalike accounts from best customers"
  category: "enrichment"
  source: "https://alexandria.firecrawl.dev/tools/lookalike-accounts-from-best-customers"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/lookalike-accounts-from-best-customers](https://alexandria.firecrawl.dev/tools/lookalike-accounts-from-best-customers). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Lookalike accounts from best customers

For five to twenty best-customer domains and the current customer list to exclude.

## Profile the seeds

1. Enrich each seed with @[Apollo · Company enrichment](alexandria:apollo/companies/enrich) (domain) and @[FullEnrich · Company lookup](alexandria:fullenrich/companies/lookup) (domain): industry, specialties, technologies, headcount and region. Note the traits most seeds share.

## Find lookalikes

2. Search @[FullEnrich · Company search](alexandria:fullenrich/companies/search) with the shared industries, specialties and headcounts.
3. Search @[People Data Labs · Company search](alexandria:people-data-labs/company/search) with the same traits as SQL for a second list.
4. Rank survivors by recent growth with @[Similarweb · Traffic and engagement](alexandria:similarweb/web/traffic) (domain, latest six published months, metrics visits; through the 10th UTC stop two months back).

## Write the lookalike list

- **Shared traits:** what the seeds have in common.
- **Lookalikes:** company, traits matched, traffic trend.
- **Excluded:** current customers removed.
- **Sources:** cite every field to the capability and record it came from. Mark what could not be found rather than guessing.
