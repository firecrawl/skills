---
name: search-first-prospect-list
description: "Use when a team needs contacts for a role at a set of companies and has no names yet. Searches for free first, reveals only the people worth paying for, then finds verified work emails in cost order so nobody is enriched twice."
metadata:
  title: "Search-first prospect list"
  category: "enrichment"
  source: "https://alexandria.firecrawl.dev/tools/search-first-prospect-list"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/search-first-prospect-list](https://alexandria.firecrawl.dev/tools/search-first-prospect-list). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Search-first prospect list

For a set of target companies (domains) and the roles to reach (for example VP of Sales, Head of RevOps). Searching is free; every later step costs, so each one runs only on what the step before kept.

## 1. Who exists

1. List people at each domain with @[Apollo · Person search](alexandria:apollo/people/search) (q_organization_domains_list, person_titles, person_locations if the territory matters, per_page 100). Read the previews and keep at most three people per company who fit the brief.

## 2. Reveal the keepers

2. Resolve each kept person with @[Apollo · Person match](alexandria:apollo/people/match) (id from the search). Do not set reveal_personal_emails.
3. Where Apollo returns thinly for a company, cover the gap with @[FullEnrich · People search](alexandria:fullenrich/people/search) (current_company_domains, current_position_titles).

## 3. Find the email

4. For people Apollo matched without an email, ask @[FullEnrich · Work email](alexandria:fullenrich/contacts/work-email) (first_name, last_name, domain, linkedin_url when held), up to ten people per call.
5. For rows still empty, try @[Data Legion · Person enrichment (base-with-contact)](alexandria:datalegion/people/enrich-base-with-contact) (full_name, company, min_confidence 0.8) and keep only addresses on the company's own domain.

## Write the list

- **Rows:** name, title, company, domain, LinkedIn URL, work email, source that answered.
- **Coverage:** companies with no fitting person, and people with no email.
- **Spend:** reveals and email lookups run, against people kept after the free search.
- **Sources:** cite every field to the capability and record it came from. Mark what could not be found rather than guessing.
