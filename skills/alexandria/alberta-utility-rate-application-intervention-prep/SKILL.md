---
name: alberta-utility-rate-application-intervention-prep
description: "Use when a consumer advocate or regulatory analyst intervening at the Alberta Utilities Commission is preparing on a utility's rate application. Finds the open proceeding, its filings and the decision text of the last comparable case, the hearing calendar, and inflation to test the requested increase, then lists issues to raise."
metadata:
  title: "Alberta utility rate application intervention prep"
  category: "energy"
  source: "https://alexandria.firecrawl.dev/tools/alberta-utility-rate-application-intervention-prep"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/alberta-utility-rate-application-intervention-prep](https://alexandria.firecrawl.dev/tools/alberta-utility-rate-application-intervention-prep). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Alberta utility rate application intervention prep

For one utility's rate or tariff application. The proceeding id from step 1 carries into documents and events.

## 1. The proceeding

1. Find the application with @[Alberta Utilities Commission · List current applications](alexandria:auc-ab-ca/regulatory-decision/list_current_applications) (applicant) or @[Alberta Utilities Commission · Search](alexandria:auc-ab-ca/regulatory-decision/search). Carry the proceeding_id.
2. List its public documents with @[Alberta Utilities Commission · List documents](alexandria:auc-ab-ca/regulatory-decision/list_documents) (proceeding_id).

## 2. What was decided last time

3. Find the utility's last comparable decision with @[Alberta Utilities Commission · Search](alexandria:auc-ab-ca/regulatory-decision/search) and read it with @[Alberta Utilities Commission · Get document](alexandria:auc-ab-ca/regulatory-decision/get_document). Note approved return, disallowed costs and directions the utility had to follow.

## 3. Dates

4. Read @[Alberta Utilities Commission · List events](alexandria:auc-ab-ca/regulatory-decision/list_events) for the next three months to find the hearing and deadlines.

## 4. Is the ask reasonable

5. Find Canada consumer price inflation with @[FRED · Series search](alexandria:fred/series/search) (search_text) and read it with @[FRED · Series observations](alexandria:fred/series/observations) (series_id, observation_start and observation_end for the test years, units pc1). Compare it with the requested increase.

## Write the intervention brief

- **Ask:** what the utility requests, from its filings.
- **Last decision:** directions and disallowances that should carry over.
- **Issues:** requested increase versus inflation, unmet directions, cost items to test.
- **Dates:** hearing and filing deadlines.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
