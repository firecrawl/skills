---
name: music-discovery-from-charts
description: "Use when a listener, playlist curator or music marketer wants new songs or artists to try, starting from a song, an artist or a country's charts. Reads Spotify, Apple Music and Shazam chart positions and stream histories, finds what is rising, and checks the artist's SoundCloud presence, returning a ranked discovery list with why each pick fits."
metadata:
  title: "Music discovery from charts"
  category: "music"
  source: "https://alexandria.firecrawl.dev/tools/music-discovery-from-charts"
  generated-from: "firecrawl/exchange"
---

> Generated from Firecrawl Alexandria: [alexandria.firecrawl.dev/tools/music-discovery-from-charts](https://alexandria.firecrawl.dev/tools/music-discovery-from-charts). Each `alexandria:<provider>/<capability>` link is an Alexandria tool: run it with `firecrawl scrape <provider>/<capability> --options '<input JSON>'` or the Firecrawl MCP, as the `firecrawl-alexandria` skill describes.

# Music discovery from charts

For a seed (a song, an artist, a genre or mood the user names) and a market (country). Public chart and profile data only: there is no access to the user's own listening history, so say so when the request was for "personalized" picks.

## 1. What is charting

1. Read @[Kworb · Charts overview](alexandria:kworb-net/music-charts/charts_overview) to get the codes for the user's country.
2. Read @[Kworb · Spotify country chart](alexandria:kworb-net/music-charts/spotify_country_chart) (daily) and @[Kworb · Service country chart](alexandria:kworb-net/music-charts/service_country_chart) for Apple Music and Shazam. Shazam ranks lead streaming ranks, so a track high on Shazam and low on Spotify is an early pick.

## 2. What is rising

3. For candidates near the seed's style, read @[Kworb · Spotify track history](alexandria:kworb-net/music-charts/spotify_track_history) and keep tracks whose position or daily streams climbed over the last two weeks.
4. For the seed artist and each candidate artist, read @[Kworb · Spotify artist songs](alexandria:kworb-net/music-charts/spotify_artist_songs) for their other tracks and total streams, which separates one-off hits from artists worth following.

## 3. Beyond the charts

5. Search the seed artist and genre on @[SoundCloud · Search](alexandria:soundcloud-com/profiles/search) and read @[SoundCloud · List user tracks](alexandria:soundcloud-com/profiles/list_user_tracks) for recent uploads, remixes and collaborators not yet on the charts.

## Write the list

- **Ranked picks:** title, artist, why it fits the seed (shared chart neighborhood, collaborator, same rise), current chart position and trend.
- **Early signals:** tracks rising on Shazam or SoundCloud before streaming charts.
- **Sources:** cite each position and stream count to its capability and date; never invent play counts.
