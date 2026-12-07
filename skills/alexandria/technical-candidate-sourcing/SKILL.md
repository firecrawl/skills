---
name: technical-candidate-sourcing
description: "Use when a recruiter needs engineers with specific skills. Finds people by skill, title and location, adds open-source evidence, and finds a contact route for the shortlist."
metadata:
  title: "Technical candidate sourcing"
  category: "enrichment"
  source: "https://alexandria.firecrawl.dev/tools/technical-candidate-sourcing"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/technical-candidate-sourcing](https://alexandria.firecrawl.dev/tools/technical-candidate-sourcing). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Technical candidate sourcing

Given the role, required skills, locations and seniority. Reveal personal email or phone only where your policy and the contact's jurisdiction allow it.

## Find people

1. Search @[FullEnrich · People search](alexandria:fullenrich/people/search) (person_skills, current_position_titles, person_locations).
2. Find open-source evidence: search @[GitHub · Search repos](alexandria:github-com/repositories/search_repos) for the key technology and read @[GitHub · Contributors](alexandria:github-com/repositories/contributors) on the top repositories, matching names to candidates.

## Reach

3. Confirm each shortlisted candidate's current role with @[FullEnrich · Person lookup](alexandria:fullenrich/people/lookup).
4. Find a personal email for the shortlist with @[FullEnrich · Personal email](alexandria:fullenrich/contacts/personal-email).

## Write the shortlist

- **Candidates:** name, title, company, skills matched, location.
- **Evidence:** repositories and contributions.
- **Contact:** email and source.
- **Sources:** cite every field to the capability and record it came from. Mark what could not be found rather than guessing.
