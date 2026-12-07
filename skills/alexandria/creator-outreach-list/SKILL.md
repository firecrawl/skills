---
name: creator-outreach-list
description: "Use when a brand or agency needs creators to partner with. Finds Instagram and TikTok creators by niche, checks audience size and engagement, and enriches the person behind each account."
metadata:
  title: "Creator outreach list"
  category: "enrichment"
  source: "https://alexandria.firecrawl.dev/tools/creator-outreach-list"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/creator-outreach-list](https://alexandria.firecrawl.dev/tools/creator-outreach-list). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Creator outreach list

Given a niche (keywords for bio and captions), platforms and a follower range.

## Find creators

1. Search @[Oriane · Search Instagram profiles](alexandria:oriane/instagram/profiles-search) (bio keywords, sort by followers) and @[Oriane · Search TikTok profiles](alexandria:oriane/tiktok/profiles-search) (bio keywords).
2. Read each candidate with @[Oriane · Look up Instagram profile](alexandria:oriane/instagram/profile-lookup) (url) for followers, engagement and recent posts.

## The person

3. Enrich the person behind each account with @[Data Legion · Person enrichment (base-no-contact)](alexandria:datalegion/people/enrich-base-no-contact) (social_url) for name, location and any agency or company.

## Write the creator list

- **Creators:** handle, platform, followers, engagement, niche fit.
- **Person:** name, location, management or agency.
- **Shortlist:** top ten with one reason each.
- **Sources:** cite every field to the capability and record it came from. Mark what could not be found rather than guessing.
