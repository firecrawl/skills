---
name: buying-committee-map
description: "Use when an account executive needs the people who will decide, influence and block a deal at one target account. Finds them by title and seniority, confirms each and adds verified work emails."
metadata:
  title: "Buying committee map"
  category: "enrichment"
  source: "https://alexandria.firecrawl.dev/tools/buying-committee-map"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/buying-committee-map](https://alexandria.firecrawl.dev/tools/buying-committee-map). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Buying committee map

For one account (company name and domain) and the product being sold, with the roles that usually buy it.

## Find the people

1. List people at the domain with @[Apollo · Person search](alexandria:apollo/people/search) (q_organization_domains_list, person_titles for the economic buyer, champion, technical evaluator and procurement).
2. Cover gaps with @[FullEnrich · People search](alexandria:fullenrich/people/search) (current_position_titles, company domain) for teams Apollo returns thinly.

## Confirm and reach

3. Confirm current role and tenure with @[FullEnrich · Person lookup](alexandria:fullenrich/people/lookup) (person_professional_network_url).
4. Get work emails for the confirmed people with @[FullEnrich · Work email](alexandria:fullenrich/contacts/work-email).

## Write the committee map

- **Roles:** economic buyer, champion, evaluator, blocker, each with name, title and months in role.
- **Reach:** work email and source.
- **Gaps:** roles with no one found, and the title to search next.
- **Sources:** cite every field to the capability and record it came from. Mark what could not be found rather than guessing.
