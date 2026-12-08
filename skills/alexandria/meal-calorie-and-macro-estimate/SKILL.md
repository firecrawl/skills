---
name: meal-calorie-and-macro-estimate
description: "Use when someone logging food asks how many calories and how much protein, carbs and fat are in a meal they describe, or in a packaged product by name or barcode. Matches each item to USDA FoodData Central or, for branded products, Open Food Facts, scales to the portion, and returns a per-item and total nutrition log."
metadata:
  title: "Meal calorie and macro estimate"
  category: "nutrition"
  source: "https://alexandria.firecrawl.dev/tools/meal-calorie-and-macro-estimate"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/meal-calorie-and-macro-estimate](https://alexandria.firecrawl.dev/tools/meal-calorie-and-macro-estimate). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Meal calorie and macro estimate

For a meal described in words ("two eggs, a slice of sourdough with butter, a latte with oat milk") or a list of packaged products. Ask for a portion only when the guess would change the total by a lot; otherwise state the portion you assumed.

## 1. Split the meal

1. Break the description into items with an amount and unit each. Convert household measures to grams with the food's own portions where FoodData Central lists them.

## 2. Whole and generic foods

2. Search each item with @[USDA FoodData Central · Search foods](alexandria:fdc-nal-usda-gov/foods/search_foods), preferring Foundation, SR Legacy or Survey (FNDDS) records, and keep the best fdc_id.
3. Read @[USDA FoodData Central · Get food](alexandria:fdc-nal-usda-gov/foods/get_food) for energy, protein, total fat, saturated fat, carbohydrate, fiber, sugars and sodium per 100 g, and its portion weights.

## 3. Branded and packaged products

4. Find a branded item with @[Open Food Facts · Search](alexandria:world-openfoodfacts-org/foods/search) (or its barcode directly) and read @[Open Food Facts · Product](alexandria:world-openfoodfacts-org/foods/product) for nutriments per 100 g and per serving, serving size, allergens and Nutri-Score.
5. If Open Food Facts lacks the product, search FoodData Central Branded Foods by brand and name before falling back to a generic match, and label it as generic.

## Write the log

- **Per item:** food, matched record and source, grams, calories, protein, carbs, fat, fiber, sodium.
- **Total:** the same columns summed, plus the share of calories from protein, carbs and fat.
- **Notes:** assumed portions, cooking oil not stated, and any generic substitute used. This is an estimate, not medical or dietetic advice.
