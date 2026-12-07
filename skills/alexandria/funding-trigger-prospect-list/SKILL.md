---
name: funding-trigger-prospect-list
description: "Use when sales wants to reach companies that just raised. Finds recent rounds in your sectors, profiles each company and names the leaders to contact while the budget is fresh."
metadata:
  title: "Funding trigger prospect list"
  category: "enrichment"
  source: "https://alexandria.firecrawl.dev/tools/funding-trigger-prospect-list"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/funding-trigger-prospect-list](https://alexandria.firecrawl.dev/tools/funding-trigger-prospect-list). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Funding trigger prospect list

Given target sectors, stages and a look-back window (for example the last 30 days).

## Who raised

1. Search @[Fireround · Search funding rounds](alexandria:fireround/rounds/search) (sector, stage, since, min_usd) and keep rounds marked certain.
2. Read each company with @[Fireround · A company's profile and funding](alexandria:fireround/companies/profile): what it does, total raised, investors and headcount.

## Who to call

3. Find leaders in the buying function with @[Apollo · Person search](alexandria:apollo/people/search) (q_organization_domains_list, person_titles).
4. Get their work emails with @[FullEnrich · Work email](alexandria:fullenrich/contacts/work-email).

## Write the trigger list

- **Companies:** name, round, amount, date, lead investor.
- **Contacts:** name, title, email per company.
- **Opening line:** one per company tied to what the round funds.
- **Sources:** cite every field to the capability and record it came from. Mark what could not be found rather than guessing.
