---
name: yc-batch-founder-outreach
description: "Use when a company sells to startups and wants a contact list for a Y Combinator batch, industry or hiring cohort: each company with its founders' verified work emails."
metadata:
  title: "YC batch founder outreach"
  category: "enrichment"
  source: "https://alexandria.firecrawl.dev/tools/yc-batch-founder-outreach"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/yc-batch-founder-outreach](https://alexandria.firecrawl.dev/tools/yc-batch-founder-outreach). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# YC batch founder outreach

For a cohort in the YC directory (a batch such as Summer 2025, an industry or tag, and optionally only companies hiring). The company website is the key for every later step.

## 1. The cohort

1. List companies with @[Y Combinator · Search](alexandria:ycombinator-com/companies/search) (batch, industry or tag, hiring true if only growing teams matter, status Active). Page through the cohort and keep name, one-liner, website, team size and location.

## 2. The founders

2. Find the founders with @[FullEnrich · People search](alexandria:fullenrich/people/search) (current_company_domains the website domain, current_position_titles founder, co-founder, CEO, CTO).
3. Where search returns nobody, resolve a named founder with @[FullEnrich · Person lookup](alexandria:fullenrich/people/lookup) (person_name with company_domain).

## 3. The email

4. Ask @[FullEnrich · Work email](alexandria:fullenrich/contacts/work-email) (first_name, last_name, domain, linkedin_url) for the founders found, up to ten per call.

## Write the outreach list

- **Rows:** company, batch, one-liner, team size, hiring, founder name and title, LinkedIn URL, work email.
- **Angle:** one line per company tying its one-liner to what is being sold.
- **Coverage:** companies with no founder or no email found.
- **Sources:** cite every field to the capability and record it came from. Mark what could not be found rather than guessing.
