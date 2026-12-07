---
name: alberta-energy-project-regulatory-tracker
description: "Use when a developer, investor, landowner or lender needs to know where an Alberta oil, gas, pipeline or power project sits with its regulators. Finds the AER applications and decisions, the AUC proceedings and hearing dates, and recent news, and builds one dated timeline with the next regulatory milestone."
metadata:
  title: "Alberta energy project regulatory tracker"
  category: "energy"
  source: "https://alexandria.firecrawl.dev/tools/alberta-energy-project-regulatory-tracker"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/alberta-energy-project-regulatory-tracker](https://alexandria.firecrawl.dev/tools/alberta-energy-project-regulatory-tracker). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Alberta energy project regulatory tracker

For one company or project name. Application and proceeding numbers found early are reused to read each decision.

## 1. Energy regulator record

1. Search @[Alberta Energy Regulator · Site search](alexandria:aer-ca/energy-regulator-decisions-directives-notices/site_search) for the company and project. Collect application numbers.
2. For each, read @[Alberta Energy Regulator · Get public notice](alexandria:aer-ca/energy-regulator-decisions-directives-notices/get_public_notice) and @[Alberta Energy Regulator · Get published decision](alexandria:aer-ca/energy-regulator-decisions-directives-notices/get_published_decision): filing date, notice date, decision and date if decided.

## 2. Utilities commission record

3. For power plants, transmission or gas utility matters, check @[Alberta Utilities Commission · List current applications](alexandria:auc-ab-ca/regulatory-decision/list_current_applications) (applicant the company) and @[Alberta Utilities Commission · List documents](alexandria:auc-ab-ca/regulatory-decision/list_documents) for decisions and notices. Read the latest decision text with @[Alberta Utilities Commission · Get document](alexandria:auc-ab-ca/regulatory-decision/get_document).
4. List upcoming hearings with @[Alberta Utilities Commission · List events](alexandria:auc-ab-ca/regulatory-decision/list_events) for the next 90 days and keep any tied to the proceeding.

## 3. Outside view

5. Search @[CBC · Search articles](alexandria:cbc-ca/news/search_articles) for the project name to catch landowner, Indigenous or municipal opposition that often precedes a hearing.

## Write the tracker

- **Timeline:** every filing, notice, hearing and decision, dated, with its number and regulator.
- **Status:** pending, approved with conditions, denied, or under review.
- **Next milestone:** the next hearing or decision date and what it decides.
- **Risks:** objections or conditions quoted from decisions or coverage.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
