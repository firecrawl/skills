---
name: bounced-email-repair
description: "Use when an email campaign returns bounces. Works out whether each person left or the address changed, finds the replacement address or the successor in the role."
metadata:
  title: "Bounced email repair"
  category: "enrichment"
  source: "https://alexandria.firecrawl.dev/tools/bounced-email-repair"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/bounced-email-repair](https://alexandria.firecrawl.dev/tools/bounced-email-repair). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Bounced email repair

For the bounced list (name, email, company domain, title).

## Left or moved

1. Check each person with @[FullEnrich · Person lookup](alexandria:fullenrich/people/lookup) (person_name with company_domain).
2. Re-check unresolved people with @[Apollo · Person match](alexandria:apollo/people/match) (name, domain).

## Replace

3. For people still at the company, find the current address with @[FullEnrich · Work email](alexandria:fullenrich/contacts/work-email).
4. For people who left, find their successor with @[Apollo · Person search](alexandria:apollo/people/search) (q_organization_domains_list, person_titles matching the old title).

## Write the repair list

- **Fixed:** person, new email.
- **Moved:** person, new company (a lead in its own right).
- **Successors:** new person in the role, title, email.
- **Sources:** cite every field to the capability and record it came from. Mark what could not be found rather than guessing.
