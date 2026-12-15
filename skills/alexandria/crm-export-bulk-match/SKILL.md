---
name: crm-export-bulk-match
description: "Use when a CRM or spreadsheet export of known contacts needs current titles and verified emails in bulk. Matches ten at a time, fills misses with a second source and flags people who have changed company."
metadata:
  title: "CRM export bulk match"
  category: "enrichment"
  source: "https://alexandria.firecrawl.dev/tools/crm-export-bulk-match"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/crm-export-bulk-match](https://alexandria.firecrawl.dev/tools/crm-export-bulk-match). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# CRM export bulk match

For an export of known contacts (name, company domain, email or LinkedIn URL where held). Unmatched records are free in the first step, so send every row.

## 1. Match in batches

1. Send the rows ten at a time synchronously (or up to 500 per job with `async: true`) to @[Apollo · Bulk people enrichment](alexandria:apollo/people/bulk-match) (details with name and domain, linkedin_url or email when held). Leave reveal_personal_emails off.
2. Keep the matched title, company and email, and note rows whose matched company differs from the export.

## 2. Fill the misses

3. For rows with no match or no email, ask @[FullEnrich · Work email](alexandria:fullenrich/contacts/work-email) (first_name, last_name, domain, linkedin_url), up to ten per call.
4. For rows still empty, try @[Data Legion · Person enrichment (base-with-contact)](alexandria:datalegion/people/enrich-base-with-contact) (full_name, company, min_confidence 0.8) and keep only work-domain addresses.

## 3. Catch the movers

5. For rows whose company changed, or whose email came back invalid, confirm the current employer with @[FullEnrich · Person lookup](alexandria:fullenrich/people/lookup) (person_professional_network_url, or person_name with company_domain).

## Write the refreshed export

- **Rows:** the original columns, then current title, current company, work email, source, and a changed flag.
- **Movers:** people who left, with their new employer (a lead in its own right).
- **Coverage:** matched, filled by a second source, still missing.
- **Sources:** cite every field to the capability and record it came from. Mark what could not be found rather than guessing.
