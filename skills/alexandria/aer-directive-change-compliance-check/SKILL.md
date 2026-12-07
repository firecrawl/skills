---
name: aer-directive-change-compliance-check
description: "Use when a regulatory compliance coordinator at an Alberta oil and gas producer needs to know what changed in recent AER bulletins and directives. Reads new bulletins, the directives they announce with effective dates, the regulations they rely on and any Alberta Gazette notices, then lists required actions."
metadata:
  title: "AER directive change compliance check"
  category: "energy"
  source: "https://alexandria.firecrawl.dev/tools/aer-directive-change-compliance-check"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/aer-directive-change-compliance-check](https://alexandria.firecrawl.dev/tools/aer-directive-change-compliance-check). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# AER directive change compliance check

For the last one to three months. Bulletin numbers from step 1 carry into directive reads.

## 1. What was announced

1. List recent bulletins with @[Alberta Energy Regulator · List publications](alexandria:aer-ca/energy-regulator-decisions-directives-notices/list_publications) (collection bulletins, newest first).
2. Read each with @[Alberta Energy Regulator · Get bulletin](alexandria:aer-ca/energy-regulator-decisions-directives-notices/get_bulletin) and note the directives it announces.

## 2. What changed

3. Read each announced directive with @[Alberta Energy Regulator · Get directive](alexandria:aer-ca/energy-regulator-decisions-directives-notices/get_directive) for edition, effective date and summary. Note new reporting, testing or deadline requirements.

## 3. The legal basis

4. Search the regulation a directive cites with @[Alberta King's Printer · Search legislation](alexandria:kings-printer-alberta-ca/legislation/search_legislation) and read the section with @[Alberta King's Printer · Get legislation](alexandria:kings-printer-alberta-ca/legislation/get_legislation).
5. List recent Alberta Gazette Part II issues with @[Alberta King's Printer · List gazette issues](alexandria:kings-printer-alberta-ca/legislation/list_gazette_issues) to catch regulation amendments that came with the change.

## Write the compliance check

- **Changes:** directive, edition, effective date, what changed.
- **Actions:** who in operations must do what by when.
- **Legal basis:** regulation and section cited.
- **Uncertain:** transition rules the sources do not spell out.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
