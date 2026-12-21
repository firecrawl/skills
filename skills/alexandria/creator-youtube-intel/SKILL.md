---
name: creator-youtube-intel
description: "Use when a creator, agency or brand asks how many people search YouTube for a keyword and how crowded it is, roughly what a video or channel earns from YouTube, or which channels and thumbnails look like theirs. Three recipes, each an estimate with its components shown: Keyword volume estimate (Google volume scaled by YouTube versus web search interest, plus a competition score from YouTube search), Earnings estimate (views times a cited RPM-by-niche range, always low to high) and Similar channels and thumbnails (lookalike channels and visual search on a thumbnail)."
metadata:
  title: "Creator YouTube intel"
  category: "creators"
  source: "https://alexandria.firecrawl.dev/tools/creator-youtube-intel"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/creator-youtube-intel](https://alexandria.firecrawl.dev/tools/creator-youtube-intel). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Creator YouTube intel

Three tools a creator asks for by name: **Keyword volume estimate**, **Earnings estimate** and **Similar channels and thumbnails**. Run only the ones asked for. Each one is arithmetic on public data that you do yourself: write out every component, the formula with the numbers put in, and the result. None of these is a YouTube Analytics figure. Call them estimates every time they appear, in tables and in prose. For breakout videos, use the Creator outlier research skill.

## Keyword volume estimate

For 1 to 5 keywords and a country (default the United States). Batch all keywords into each call.

1. Read @[DataForSEO · Keyword search volume](alexandria:dataforseo/keywords/search-volume) with every keyword in `keywords` and the country in `location_name` (for example "United States"). For each keyword take `search_volume` as **G**, the average monthly Google searches over the last 12 months, and `monthly_searches` for the trend. One call costs the same for 1 or 1000 keywords.
2. Read @[Trends · Interest over time](alexandria:firecrawl-trends/trends/interest_over_time) with the same `keywords`, `geo` as the two-letter country code, `time: "today 12-m"` and `property: "youtube"`. Take each keyword's value in `averages` as **y**.
3. Read the same capability again with identical inputs and `property: "web"`. Take each keyword's average as **w**.
4. For each keyword, read @[ScrapeCreators · YouTube search](alexandria:scrapecreators/youtube/search) with the keyword as `query` and no other filter. Use the `videos` array (up to 20 results), each with `viewCountInt` and `publishedTimeText`.

Trends scales every request to its own peak, so a YouTube value never compares directly with a web value. Shares within one keyword set do compare, which is why steps 2 and 3 use the same keywords.

- YouTube share: `ys = y / sum of y over the set`. Web share: `ws = w / sum of w over the set`.
- YouTube lean: `L = ys / ws`. Above 1 means the keyword is searched relatively more on YouTube than on Google.
- **Estimated YouTube searches a month = G x L**, rounded to two significant figures and written as "about N a month (estimate)".

Say plainly what the estimate assumes: the keyword set as a whole is searched about as often on YouTube as on Google. It ranks keywords against each other well; the absolute level is its weakest part. With a single keyword L is 1 by construction and the estimate equals G, so compare at least two related keywords. When a keyword's `w` or `y` is 0 or `has_data` is false, Trends is too coarse for it: report G alone and say the YouTube lean is unavailable. When either is under 5, one point moves L by 20% or more: report the estimate marked low precision, or chart that keyword again with smaller neighbours. When G is null (Google Ads withholds some categories), report no estimate.

**Competition score**, from the search results in step 4:

- **M** = the median `viewCountInt` of the videos returned. **n** = how many there are.
- **Competition = 100 x (log10(M) - 3) / 3**, clamped to 0 to 100 and rounded. A median of 1,000 views scores 0, 10,000 scores 33, 100,000 scores 67 and 1,000,000 or more scores 100.
- **Fresh share F** = videos whose `publishedTimeText` is in hours, days, weeks or months (under a year) divided by n. A high F means new uploads still rank for this search; a low F means old videos hold it.

Report a table of keyword, G, y, w, L, estimated YouTube searches a month (estimate), M, competition, F and n. The competition score is this skill's own measure of the views a new video competes with, not vidIQ's score; say so.

## Earnings estimate

For one video, or a channel's uploads in a window. This is what YouTube pays the creator per view (RPM), only if the channel is in the YouTube Partner Program. RPM is mostly ads but also counts the other revenue YouTube pays through (YouTube Premium, and memberships, Super Chat and similar where the channel has them), so call it "YouTube revenue", never "ad revenue". Sponsorships, affiliate and merchandise are not in it. Never give one number: always a low to high range.

1. For a video, read @[ScrapeCreators · YouTube video](alexandria:scrapecreators/youtube/video) with `https://www.youtube.com/watch?v=<id>` and take `viewCountInt` as **V**. Pass a Short in that same watch form: a `/shorts/` URL came back without a view count. `type` reads `video` for Shorts too, so take the format from where the video was found (the `shorts` array of a search, or a `/shorts/` link). For a channel, read @[ScrapeCreators · YouTube channel videos](alexandria:scrapecreators/youtube/channel-videos) with `handle` and `sort: latest`, follow `continuationToken` until the window is covered, and sum `viewCountInt` over the uploads in the window. Say that this counts those uploads' views to date, not the channel's monthly total: views on older uploads are not visible.
   Keep long-form and Shorts views apart: **V_long** and **V_shorts**. Never apply one format's formula to the other's views. When a channel's Shorts are not in the list, say its Shorts revenue is not counted.
2. Pick the niche row below from what the channel publishes (its titles and topics) and say why. When two rows fit, show both ranges.
3. Long-form: **low = V_long / 1000 x P25**, **high = V_long / 1000 x P75**.
4. Shorts: **low = V_shorts / 1000 x P25 x 0.03**, **high = V_shorts / 1000 x P75 x 0.14**. AIR's Shorts study found Shorts RPM at 3% to 14% of long-form RPM in almost every niche.
5. For a mix, add the lows together and the highs together. Write the result as "estimated YouTube revenue: $low to $high", with V_long and V_shorts, the row used, its P25 and P75, the Shorts factor when used, and the formula with the numbers in. Round to two significant figures.

RPM is what the creator receives per 1,000 views after YouTube's share, counting views that showed no ad, so no further cut applies. The country of the audience moves RPM more than anything visible from outside; say so when the audience is likely outside the US, UK, Canada or Australia.

Long-form RPM by niche, US dollars per 1,000 views. P25 and P75 bound the middle half of channels in each niche.

| Niche | P25 (low) | Median | P75 (high) |
| --- | --- | --- | --- |
| Education & Science | 2.31 | 10.22 | 19.50 |
| Transport* | 3.17 | 5.69 | 9.81 |
| Lifestyle | 1.77 | 2.98 | 5.24 |
| News & Politics* | 1.79 | 2.60 | 3.62 |
| Entertainment | 0.88 | 2.43 | 5.02 |
| Crafting & Handmade | 1.00 | 2.39 | 3.90 |
| Gadgets & Tech | 0.70 | 2.33 | 3.71 |
| Music | 1.35 | 2.28 | 4.16 |
| Food & Cooking* | 1.50 | 2.25 | 3.11 |
| Gaming | 0.70 | 2.05 | 3.62 |
| Business & Finance* | 0.73 | 2.01 | 5.17 |
| Health & Sport | 0.72 | 1.23 | 1.53 |
| Kids & Teens | 0.16 | 0.33 | 0.88 |

\* Fewer than ten channels in the sample: read as a direction and say so.

Sources:

- AIR Media-Tech, "Which YouTube Niche Makes the Most Money in 2026? Ranked by Real RPM and CPM", published 2026-07-01: YouTube Studio data of 300 monetized channels, May 2025 to May 2026. https://air.io/en/air-data-findings/which-youtube-niche-makes-the-most-money-in-2026-ranked-by-real-rpm-and-cpm
- AIR Media-Tech, "What Is YouTube Shorts RPM in Your Niche in 2026?", published 2026-09-17: YouTube Analytics API data of 274 channels, full-year medians; Shorts RPM is 3% to 14% of long-form RPM. https://air.io/en/air-data-findings/what-is-youtube-shorts-rpm-in-your-niche-in-2026
- YouTube Help, "YouTube Shorts monetization policies": Shorts are paid 45% of the revenue allocated to the creator from the Creator Pool, separate from long-form ads. https://support.google.com/youtube/answer/12504220

Cite the table's source and date beside every earnings figure.

## Similar channels and thumbnails

For a channel, and optionally one of its videos.

1. Read @[Influencers.club · Similar creators](alexandria:influencers-club/creators/similar) with `platform: "youtube"`, `filter_key: "url"`, the channel URL (https://www.youtube.com/@handle) as `filter_value` and `paging: {"limit": N, "page": 0}`, where N is the number of channels the user asked for, at most 5 (5 when they did not say). It is priced per creator returned. `filters` narrows the pool, for example `{"keywords_in_video_titles": ["espresso"]}`. Each account has `username`, `followers`, `engagement_percent` and `similarity_score`.
2. Lookalike lists can include big general channels and off-topic ones. Before reporting a channel, read its latest uploads with @[ScrapeCreators · YouTube channel videos](alexandria:scrapecreators/youtube/channel-videos) (`handle` without @, `sort: latest`) and keep it only when its recent titles share the source channel's topic. List the dropped ones with the reason.
3. For thumbnails, take the video's id (from its URL, or the top outlier from Creator outlier research) and build `https://i.ytimg.com/vi/<id>/hqdefault.jpg`. Read @[Oriane · Create a visual asset](alexandria:oriane/assets/create-visual) with that URL as `imageUrl` and keep `data.id`. Oriane keeps the image permanently and it cannot be deleted, so use public thumbnails only. Reuse the id for later pages and platforms.
4. Read @[Oriane · Search YouTube videos](alexandria:oriane/youtube/posts-search) with `visualAssetIds: [<id>]`, `sort: "visualSimilarity"`, `projection: "basic"` and `limit: 10`. Results come most similar first, with `title`, `profileHandle`, `viewsCount`, `publishedAt`, `thumbnailMediaUrl` and `postUrl`. No score is returned; `visualMinScore` (0 to 1) drops weaker matches. Visual matches can come from any topic: that is the point of a thumbnail search, so mark which ones are in the creator's niche.

Report the similar channels (username, followers, engagement, similarity score, kept or dropped and why) and the lookalike thumbnails (rank, title, channel, views, publish date, thumbnail link). A channel that shows up in both lists is the strongest match; say which ones do.

## Caveats and sources

- Cite every figure to the capability and record it came from, with when it was read.
- Keep data and judgment apart: the niche row and the kept or dropped channels are your judgment; say so.
- Say what could not be found rather than guessing.
