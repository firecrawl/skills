---
name: tee-sheet-rate-benchmark
description: "Use when a golf course general manager or head pro is setting weekend green fees and wants to know what nearby courses charge. Reads the competing courses within driving distance, their tee times and rates for the same day, how golfers rate them and the forecast, then recommends where to price."
metadata:
  title: "Tee sheet rate benchmark"
  category: "sports"
  source: "https://alexandria.firecrawl.dev/tools/tee-sheet-rate-benchmark"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/tee-sheet-rate-benchmark](https://alexandria.firecrawl.dev/tools/tee-sheet-rate-benchmark). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Tee sheet rate benchmark

For your course and one play date. Facility ids from step 1 carry into tee time reads.

## 1. The competitive set

1. Find your course with @[GolfNow · Search courses](alexandria:golfnow-com/tee-times/search_courses) and read @[GolfNow · Course detail](alexandria:golfnow-com/tee-times/course_detail) for its location.
2. List courses within 20 miles with @[GolfNow · Courses near](alexandria:golfnow-com/tee-times/courses_near) for the play date and players 2.

## 2. What they charge

3. For each competitor, read @[GolfNow · Facility tee times](alexandria:golfnow-com/tee-times/facility_tee_times) for the date. Note morning, midday and twilight prices and how many times are still open.
4. Expand rates where more exist with @[GolfNow · Tee time rates](alexandria:golfnow-com/tee-times/tee_time_rates) (cart, walking, hot deal).

## 3. Quality and weather

5. Read @[GolfNow · Course reviews](alexandria:golfnow-com/tee-times/course_reviews) for the closest three competitors to see how golfers rate condition and pace.
6. Read @[National Weather Service · Forecast daily](alexandria:api-weather-gov/weather/forecast_daily) for your course if the date is within seven days.

## Write the rate benchmark

- **Rate grid:** course, morning, midday, twilight, open times, rating.
- **Position:** where your current rate sits.
- **Recommendation:** raise, hold or discount per time block, with the evidence.
- **Weather note:** rain or heat that should change the call.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
