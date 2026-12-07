---
name: produce-recall-traceback-exposure
description: "Use when a grower, packer or fresh-produce buyer hears of a foodborne outbreak or recall in a crop they handle. Pulls the matching FDA recall records, reads published outbreak investigations for the pathogen and produce, checks which retail products list the ingredient, and returns an exposure note with what to check in your own lots."
metadata:
  title: "Produce recall traceback exposure"
  category: "agriculture"
  source: "https://alexandria.firecrawl.dev/tools/produce-recall-traceback-exposure"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/produce-recall-traceback-exposure](https://alexandria.firecrawl.dev/tools/produce-recall-traceback-exposure). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Produce recall traceback exposure

For one crop (for example cucumbers, leafy greens, cantaloupe) and one pathogen if known. Firms and lot details found in step 1 drive the rest.

## 1. What has been recalled

1. Search @[FDA · Food recalls](alexandria:fda-gov/records/food_recalls) for the crop (product_description) over the last 90 days. Record recalling firm, distribution pattern, classification, reason and the codes or dates on affected product.

## 2. What investigators have found before

2. Search @[PubMed · PubMed search](alexandria:pubmed-ncbi-nlm-nih-gov/publications/search) for `<pathogen> AND <crop> AND outbreak` and read the most relevant investigations with @[PubMed · Article](alexandria:pubmed-ncbi-nlm-nih-gov/publications/article): where contamination entered (irrigation water, wash lines, harvest equipment) and how traceback ran.

## 3. Where it ends up on shelves

3. Find packaged products listing the crop as an ingredient with @[Open Food Facts · Search](alexandria:world-openfoodfacts-org/foods/search) (query the crop, your country) to see which ready-to-eat categories carry downstream exposure.
4. Check recent coverage with @[CBC · Search articles](alexandria:cbc-ca/news/search_articles) or @[Nasdaq · Topic news](alexandria:nasdaq-com/news/topic_news) for named retailers or growing regions.

## Write the exposure note

- **Recall table:** firm, product, classification, distribution, lot codes.
- **Likely entry points:** from past investigations, with citations.
- **Downstream:** product categories that use the crop.
- **Your checks:** lots, suppliers and dates to pull records for, matched to the recall details.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
