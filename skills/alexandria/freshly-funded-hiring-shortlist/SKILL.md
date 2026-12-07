---
name: freshly-funded-hiring-shortlist
description: "Use when a recruiter, agency or job seeker wants companies that just raised money but have not yet posted most of their roles. Pulls recent rounds, checks how many jobs each company already advertises against the size of the raise, and finds the founders, producing a shortlist ranked by hiring gap."
metadata:
  title: "Freshly funded hiring shortlist"
  category: "jobs"
  source: "https://alexandria.firecrawl.dev/tools/freshly-funded-hiring-shortlist"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/freshly-funded-hiring-shortlist](https://alexandria.firecrawl.dev/tools/freshly-funded-hiring-shortlist). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Freshly funded hiring shortlist

For a sector and stage, over the last 30 to 60 days. Company ids from step 1 drive every later step.

## 1. Who just raised

1. Search rounds with @[Fireround · Search funding rounds](alexandria:fireround/rounds/search) (sector, stage, since, certainty announced). Keep company, amount, lead investor and date.
2. Read each company with @[Fireround · A company's profile and funding](alexandria:fireround/companies/profile): headquarters, what it does, total raised and website.

## 2. How much they already advertise

3. For YC companies, find the slug with @[Y Combinator · Search](alexandria:ycombinator-com/companies/search) (query the name) and list roles with @[Y Combinator · Jobs](alexandria:ycombinator-com/companies/jobs): title, location, salary text and posting age.
4. For others, list openings on their Greenhouse board with @[Greenhouse · Jobs](alexandria:greenhouse-io/jobs/jobs). Companies with no board and a large raise are the earliest opportunities.

## 3. Who decides

5. Find founders and the first people-team hire with @[Apollo · Person search](alexandria:apollo/people/search) (q_organization_domains_list the website, person_titles Founder, CEO, CTO, Head of Talent).

## Write the shortlist

- **Ranked table:** company, round, date, open roles, raise per open role and decision makers.
- **Hiring gap:** companies with a large raise and few posts first; say why.
- **Next step:** a one-line outreach angle per company, tied to what the round is for.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
