---
name: competitor-displacement-list
description: "Use when a team wants accounts running a competitor's product. Finds companies by technology, sizes them, and names the owner of that tool to target with a switch offer."
metadata:
  title: "Competitor displacement list"
  category: "enrichment"
  source: "https://alexandria.firecrawl.dev/tools/competitor-displacement-list"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/competitor-displacement-list](https://alexandria.firecrawl.dev/tools/competitor-displacement-list). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Competitor displacement list

Given the competitor technologies to displace and your target headcount bands.

## Who uses it

1. Search @[Apollo · Company search](alexandria:apollo/companies/search) with currently_using_any_of_technology_uids for the competitor and organization_num_employees_ranges.
2. Add matches from @[FullEnrich · Company search](alexandria:fullenrich/companies/search) (technologies) and merge by domain.

## Who owns it

3. Profile each account with @[Apollo · Company enrichment](alexandria:apollo/companies/enrich) (domain) for the full technology list and headcount.
4. Find the tool owner with @[Apollo · Person search](alexandria:apollo/people/search) (q_organization_domains_list, person_titles for the team that runs it).

## Write the displacement list

- **Accounts:** company, competitor in use, other tools, headcount.
- **Owner:** name and title.
- **Angle:** the switch reason most likely to land, per account.
- **Sources:** cite every field to the capability and record it came from. Mark what could not be found rather than guessing.
