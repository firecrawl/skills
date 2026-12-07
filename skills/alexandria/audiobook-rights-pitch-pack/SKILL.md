---
name: audiobook-rights-pitch-pack
description: "Use when a literary agent is pitching audio rights for a client's book to audiobook publishers. Checks whether an audio edition already exists, reads the book's ratings and reviews, how often the author is discussed or booked on podcasts, and search interest, then builds a short evidence-based pitch."
metadata:
  title: "Audiobook rights pitch pack"
  category: "entertainment"
  source: "https://alexandria.firecrawl.dev/tools/audiobook-rights-pitch-pack"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/audiobook-rights-pitch-pack](https://alexandria.firecrawl.dev/tools/audiobook-rights-pitch-pack). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Audiobook rights pitch pack

For one title. The Google Play volume id from step 1 carries into reviews; the Particle slug carries into mentions.

## 1. The book

1. Find the book with @[Google Play · Search](alexandria:play-google-com/media/search) (collection books) and read @[Google Play · Book](alexandria:play-google-com/media/book) for rating, rating count, publisher and price. Confirm the edition with @[Google Play · Google books volume](alexandria:play-google-com/media/google_books_volume) by ISBN.
2. Search again with collection audiobooks to see if an audio edition exists; if it does, read @[Google Play · Audiobook](alexandria:play-google-com/media/audiobook) for narrator and publisher.

## 2. Reader voice

3. Read @[Google Play · Reviews](alexandria:play-google-com/media/reviews) for the book sorted newest. Note how readers describe the voice, pace and whether anyone asks for audio.

## 3. Audio audience proof

4. Resolve the author with @[Particle · Entity search](alexandria:particle/entities/search) and read @[Particle · Dialogue mentions of an entity](alexandria:particle/podcasts/mentions) for dialogue about them, and @[Particle · Guest profile](alexandria:particle/people/guest) if they have appeared as a guest.
5. Read @[Trends · Interest over time](alexandria:firecrawl-trends/trends/interest_over_time) for the title and author over 12 months.

## Write the pitch pack

- **Status:** audio edition exists or not; if it does, who holds it.
- **Evidence:** ratings, review themes, podcast appearances and mentions, search trend.
- **Hook:** why the book suits listening, from reader reviews.
- **Gaps:** sales figures are not in these sources.
- **Sources:** cite every figure to the capability and record it came from. Say what could not be found rather than guessing.
