---
name: new-grad-employer-outreach-list
description: "Use when a university career services director or employer relations manager wants new employers to bring to campus. Finds recently funded startups and accelerator companies posting entry-level and intern roles, checks their hiring volume and location, producing an outreach list of employers likely to recruit graduates this cycle."
metadata:
  title: "New-grad employer outreach list"
  category: "jobs"
  source: "https://alexandria.firecrawl.dev/tools/new-grad-employer-outreach-list"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/new-grad-employer-outreach-list](https://alexandria.firecrawl.dev/tools/new-grad-employer-outreach-list). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# New-grad employer outreach list

For one discipline (for example computer science, mechanical engineering, finance) and region. Fast-growing companies with fresh funding hire juniors but rarely have campus programmes.

## 1. Who just raised

1. Find companies that raised in the last six months in relevant sectors with @[Fireround · Search funded companies](alexandria:fireround/companies/search) (sector, since six months back, q the region or city). Carry domain, stage and amount raised.

## 2. Who is hiring juniors

2. List accelerator companies hiring with @[Y Combinator · Search](alexandria:ycombinator-com/companies/search) (hiring true, region, industry) and read their roles with @[Y Combinator · Jobs](alexandria:ycombinator-com/companies/jobs) (slug). Keep intern, new grad and junior roles.
3. Search entry-level postings at funded companies with @[Built In · Search](alexandria:builtin-com/jobs/search) (query the discipline plus entry level or intern) and read details with @[Built In · Job](alexandria:builtin-com/jobs/job) (url) for pay and location.
4. For companies on Greenhouse, count entry-level openings with @[Greenhouse · Search](alexandria:greenhouse-io/jobs/search) (board_token, keyword intern or new grad). For companies not on Greenhouse, run @[Hirebase · Job search](alexandria:hirebase/jobs/search) (company_domain the domain, experience_levels ["Entry-Level", "Junior / Associate"], limit 10, paging until total_count is read); for internships, run it again with job_types ["Internship"] in place of experience_levels. Leave out experience Entry: it filters by the years a posting asks for and returns mid-level and senior roles. 2 credits per job returned.

## 3. Size them

5. Read headcount and growth with @[Apollo · Company enrichment](alexandria:apollo/companies/enrich) (domain) to separate firms with room for a cohort from those hiring one person.

## Write the outreach list

- **Employers:** name, funding stage and date, junior roles open, locations, pay where posted, headcount.
- **Priority:** high when several junior roles and recent funding, medium for one role, low for funding without postings.
- **Pitch:** the event or channel to offer each (career fair, info session, job board).
- **Sources:** cite every role and round to its record. Say which companies could not be sized.
