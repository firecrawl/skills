---
name: work-email-waterfall
description: "Use when a list of names and companies needs verified work emails. Tries providers in cost order, stops at the first confident hit, and keeps which source answered so the list is auditable."
metadata:
  title: "Work email waterfall"
  category: "enrichment"
  source: "https://alexandria.firecrawl.dev/tools/work-email-waterfall"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/work-email-waterfall](https://alexandria.firecrawl.dev/tools/work-email-waterfall). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Work email waterfall

For a list of people (first name, last name, company name or domain, LinkedIn URL if held). Each step runs only for the rows the previous one left empty.

## Resolve the person

1. Confirm each row is a real, current employee with @[FullEnrich · Person lookup](alexandria:fullenrich/people/lookup) (person_name with company_domain, or person_professional_network_url). Drop rows whose current company differs and note the new employer.

## Find the email

2. Ask @[FullEnrich · Work email](alexandria:fullenrich/contacts/work-email) (first_name, last_name, domain, linkedin_url) for every confirmed row. Keep the email and its status.
3. For rows still empty, try @[Apollo · Person match](alexandria:apollo/people/match) (name with domain, or linkedin_url). Do not set reveal_personal_emails.
4. For rows still empty, try @[Data Legion · Person enrichment (base-with-contact)](alexandria:datalegion/people/enrich-base-with-contact) (full_name, company, min_confidence 0.8) and keep only work-domain addresses.

## Write the list

- **Rows:** name, company, title, work email, source that answered, confidence.
- **Coverage:** found per source and the share still missing.
- **Movers:** people who changed company, with the new employer.
- **Sources:** cite every field to the capability and record it came from. Mark what could not be found rather than guessing.
