---
name: stale-contact-refresh
description: "Use when a CRM contact list has decayed. Finds who has left, who changed title, and replaces bounced emails, so reps stop writing to people who are gone."
metadata:
  title: "Stale contact refresh"
  category: "enrichment"
  source: "https://alexandria.firecrawl.dev/tools/stale-contact-refresh"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/stale-contact-refresh](https://alexandria.firecrawl.dev/tools/stale-contact-refresh). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Stale contact refresh

For a contact export (name, company domain, title, email, LinkedIn URL where held).

## Check every contact

1. Match contacts in batches with @[Apollo · Bulk people enrichment](alexandria:apollo/people/bulk-match) (details with email or linkedin_url) for current employer and title.
2. Re-check unmatched or conflicting contacts with @[FullEnrich · Person lookup](alexandria:fullenrich/people/lookup) (person_professional_network_url, or person_name with company_domain).
3. For contacts still unresolved, try @[Data Legion · Person enrichment (base-no-contact)](alexandria:datalegion/people/enrich-base-no-contact) (full_name, company).

## Repair

4. For contacts still at the company with a new title or a bounced address, find the current work email with @[FullEnrich · Work email](alexandria:fullenrich/contacts/work-email).

## Write the refresh

- **Left the company:** contact, old company, new company if known.
- **Changed:** title or email changes, old and new.
- **Unchanged and unresolved:** counts, with the unresolved names.
- **Sources:** cite every field to the capability and record it came from. Mark what could not be found rather than guessing.
