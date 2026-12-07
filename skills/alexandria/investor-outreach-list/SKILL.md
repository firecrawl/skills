---
name: investor-outreach-list
description: "Use when a founder is preparing a raise and needs partners to approach. Finds the most active lead investors in their sector and stage, profiles each firm and finds the partner and their email."
metadata:
  title: "Investor outreach list"
  category: "enrichment"
  source: "https://alexandria.firecrawl.dev/tools/investor-outreach-list"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/investor-outreach-list](https://alexandria.firecrawl.dev/tools/investor-outreach-list). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Investor outreach list

Given the company's sector, stage and round size.

## Who leads

1. List active leads with @[Fireround · Most active lead investors](alexandria:fireround/investors/top) (sector, stage, window).
2. Read each firm with @[Fireround · An investor's profile](alexandria:fireround/investors/profile) for recent deals and check size.

## Who to email

3. Find partners at each firm with @[Apollo · Person search](alexandria:apollo/people/search) (q_organization_domains_list, person_titles 'Partner', 'Principal').
4. Get their work emails with @[FullEnrich · Work email](alexandria:fullenrich/contacts/work-email).

## Write the investor list

- **Firms:** name, recent relevant deals, typical check.
- **Partner:** name, title, email.
- **Conflicts:** portfolio companies that compete with yours.
- **Sources:** cite every field to the capability and record it came from. Mark what could not be found rather than guessing.
