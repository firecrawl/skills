---
name: account-firmographic-waterfall
description: "Use when a target account list needs firmographics (industry, headcount, HQ, tech, LinkedIn) with a source on every field. Runs company lookups in cost order, keeps the first confident answer per field and pays for premium data only on priority accounts."
metadata:
  title: "Account firmographic waterfall"
  category: "enrichment"
  source: "https://alexandria.firecrawl.dev/tools/account-firmographic-waterfall"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/account-firmographic-waterfall](https://alexandria.firecrawl.dev/tools/account-firmographic-waterfall). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Account firmographic waterfall

For a list of accounts (domain, or LinkedIn company URL), with the priority tier of each if the team has one. Each step runs only for the fields the steps before left empty.

## 1. First pass

1. Resolve every account with @[FullEnrich · Company lookup](alexandria:fullenrich/companies/lookup) (domain, or professional_network_url). Keep name, industry, headcount, HQ, founded year, technologies and LinkedIn URL.

## 2. Fill the gaps

2. For accounts or fields still empty, ask @[Data Legion · Company enrichment (base)](alexandria:datalegion/companies/enrich-base) (domain, plus name for non-US or ambiguous companies, min_confidence 0.8).
3. For accounts still unmatched, try @[Apollo · Company enrichment](alexandria:apollo/companies/enrich) (domain or linkedin_url).

## 3. Premium where it pays

4. For priority accounts only, read @[Data Legion · Company enrichment (premium)](alexandria:datalegion/companies/enrich-premium) (domain) for the fields the base passes did not return.

## Write the table

- **Columns:** domain, name, industry, headcount band, HQ city and country, founded year, technologies, LinkedIn URL, with the source beside each field.
- **Conflicts:** fields where two sources disagree, both values shown.
- **Unmatched:** accounts no source knows, and the likely reason (parked domain, rebrand, subsidiary).
- **Sources:** cite every field to the capability and record it came from. Mark what could not be found rather than guessing.
