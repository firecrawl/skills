---
name: creator-outlier-research
description: "Use when a creator, agency or brand wants to know which videos are breaking out for a channel, a competitor set or a niche, how fast they are gaining views, and what the breakouts have in common. Scores each video against the same channel's uploads of similar age, measures views per day from the publish date, reads the opening of the transcript for the hook, and adds TikTok trend signals when asked."
metadata:
  title: "Creator outlier research"
  category: "creators"
  source: "https://alexandria.firecrawl.dev/tools/creator-outlier-research"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/creator-outlier-research](https://alexandria.firecrawl.dev/tools/creator-outlier-research). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Creator outlier research

For a channel handle, a list of competitor channels, or a niche topic, plus the window (default: uploads from the last 90 days for a channel, this week or this month for a topic). Everything here is public data: there is no watch time, retention or traffic source, so never estimate them. For a keyword volume estimate, an ad earnings range or similar channels and thumbnails, use the Creator YouTube intel skill.

## 1. Collect each channel's uploads

1. Read @[ScrapeCreators · YouTube channel videos](alexandria:scrapecreators/youtube/channel-videos) with `handle` (no @) or `channelId` and `sort: latest`. Each page has about 30 uploads with `viewCountInt`, `publishedTime` and the video length; follow `continuationToken` until the window is covered. `publishedTime` is computed from a relative label such as "1 month ago", so it can be off by weeks: use it to group uploads, never for velocity.
2. For a niche instead of a channel, start with @[ScrapeCreators · YouTube search](alexandria:scrapecreators/youtube/search) with the topic as `query`, `uploadDate` (`this_week` or `this_month`), `sortBy: popular` and `type: videos` or `shorts`. Search results have no baseline, so run step 1 for each channel that appears before scoring its videos.
3. For TikTok creators, read @[ScrapeCreators · TikTok profile videos](alexandria:scrapecreators/tiktok/user-videos) with `handle` and `sort_by: latest`, paging with `max_cursor`. Use each video's play count and create time.

Keep long-form, Shorts and live replays in separate groups: they have different view curves.

## 2. Score every upload

4. **Outlier score:** a video's views divided by the median views of the same channel's other uploads of the same format published within about 30 days of it. Peers are grouped by the listed `publishedTime`, so the window is approximate; when step 6 shows a ranked video's exact date sits outside its peer group, regroup it on the exact date before reporting its score. Lifetime views favour old uploads, so never use the whole channel as the baseline. Use at least about 8 peers and say when there are fewer. Around 2x is a candidate and 4x or more a clear breakout. Rank across channels by score, never by raw views.
5. Leave out uploads under 48 hours old and flag premieres, live replays and videos with obvious outside promotion (a collaboration, a news spike) rather than calling them organic.

## 3. Confirm the outliers

6. For the top candidates only, read @[ScrapeCreators · YouTube video](alexandria:scrapecreators/youtube/video) with the watch URL. Take `viewCountInt`, `publishDate` (or `publishDateText`), likes, comments, keywords and chapters. **Views per day** is `viewCountInt` divided by days since `publishDate`, at the time of the read. When the exact date is missing, report the score and mark views per day unavailable.
7. When the user wants to know why a video worked, read @[Influencers.club · YouTube video details](alexandria:influencers-club/youtube/video-details) with the canonical watch URL and `content_type: transcript`, and quote the first 30 to 60 seconds: that is the hook. For TikTok, @[Influencers.club · Post details](alexandria:influencers-club/content/details) with `platform: tiktok`, the video id as `post_id` and `content_type: transcript`.
8. When the user asks what is trending on TikTok, read @[AnyAPI · TikTok trending hashtags](alexandria:anyapi/tiktok/trending-hashtags) for the region, `period` and, if it fits the niche, `industry`. Anonymous boards show the top 3; say so.

## Write the brief

- **Outliers:** a table of video, channel, format, publish date, age in days, views, views per day, peers used, baseline median and outlier score, with when each count was read.
- **Patterns:** what the outliers share against the channel's typical uploads (topic, title framing, length, format, the hook in the transcript), with observed data kept apart from your judgment.
- **Ideas:** three to five video ideas grounded in those patterns, each naming the outlier it builds on.
- **Caveats:** thin baselines, missing publish dates, and anything that could have driven views from outside the platform.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
