---
type: CommandRun
title: yt-dlp scrape Tommy T YouTube channel video list
description: Ran terminal command to enumerate channel UCgDAS7IWmHjvWyw6IPPQWJA videos
resource: agentmemory://observation/obs_mxyz3bn8_9a9400cb8edd
tags: ["yt-dlp", "YouTube channel scraping", "flat-playlist metadata extraction", "commandrun"]
timestamp: 2026-12-22T17:23:38.804743+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

The agent executed a terminal command using yt-dlp in flat-playlist mode against Tommy T's YouTube channel to enumerate 26 videos. Output was saved to /tmp/tommyt_channel.txt with video IDs, titles, and durations, though upload dates were unavailable (NA) in flat-playlist mode.

## Facts
- Used yt-dlp --flat-playlist to list 26 videos from YouTube channel UCgDAS7IWmHjvWyw6IPPQWJA (Tommy T)
- Results written to /tmp/tommyt_channel.txt in id|title|duration|upload_date format
- Command completed successfully with exit code 0 in 1470ms
- All upload dates returned as NA due to flat-playlist metadata limitations
- Video durations range from 178 to 327 seconds, except one album at 2799 seconds

## Concepts
- yt-dlp
- YouTube channel scraping
- flat-playlist metadata extraction

## Files
- `/tmp/tommyt_channel.txt`

_Importance: 4 · Confidence: 1_
