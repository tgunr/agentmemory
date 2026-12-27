---
type: CommandRun
title: YouTube channel handle resolution for @TommyTmusic
description: Terminal command scraped video list and parsed /tmp/tt_about.html to find canonical channel handle
resource: agentmemory://observation/obs_mxyz49pk_4f4bd8d69ca1
tags: ["YouTube channel handle resolution", "yt-dlp flat playlist scraping", "HTML parsing with grep", "canonicalBaseUrl", "commandrun"]
timestamp: 2026-12-22T17:24:22.952030+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 3
confidence: 1
---
# Summary

A terminal command used yt-dlp to list videos from the @TommyTmusic YouTube channel and then grepped a saved about page HTML file to determine the channel's canonical handle. The public handle @TommyTmusic resolves to the canonical handle @TommyT72, confirmed by canonicalBaseUrl entries in /tmp/tt_about.html. This matters for correctly identifying the channel in downstream tasks.

## Facts
- Command ran in /tmp with yt-dlp --flat-playlist against https://www.youtube.com/@TommyTmusic/videos
- Two videos listed: "Tom Taus at Ultra China Countdown Tour 2017|PZazD56ZZ0U" and "Tom Taus at Super Rave Music Festival - Beijing, China|_-XPRszuaWs"
- grep of /tmp/tt_about.html revealed canonicalBaseUrl":"/@TommyT72" three times
- @TommyT72 appears 19 times in the about HTML; @chello appears 9 times
- Exit code 0, no error; duration 2079 ms

## Concepts
- YouTube channel handle resolution
- yt-dlp flat playlist scraping
- HTML parsing with grep
- canonicalBaseUrl

## Files
- `/tmp/tt_about.html`

_Importance: 3 · Confidence: 1_
