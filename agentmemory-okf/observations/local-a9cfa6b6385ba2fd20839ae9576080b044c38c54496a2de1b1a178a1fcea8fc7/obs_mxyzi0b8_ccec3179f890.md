---
type: CommandRun
title: Downloaded Tommy T avatar and extracted YouTube video metadata
description: Ran terminal command to fetch channel avatar and scrape upload dates/titles for 26 videos via yt-dlp
resource: agentmemory://observation/obs_mxyzi0b8_ccec3179f890
tags: ["yt-dlp metadata extraction", "shell script automation", "parallel processing with xargs", "curl image download", "commandrun"]
timestamp: 2026-12-22T17:35:03.956863+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

The agent downloaded a YouTube channel avatar image and then executed a bash script that scraped upload dates and titles for 26 Tommy T videos using yt-dlp with parallel processing. The output confirms successful metadata extraction for videos spanning July to December 2026.

## Facts
- Downloaded avatar image from https://yt3.googleusercontent.com/... to /tmp/rj_thumbs/tommyt_avatar.jpg (HTTP 200, image/jpeg, 157364 bytes)
- Created shell script /tmp/tt_dates.sh using awk to parse /tmp/tommyt_channel.txt and yt-dlp to print video ID, upload date, and title
- Used xargs -P 6 for parallel yt-dlp execution across video IDs
- Script completed successfully, producing 26 lines in /tmp/tt_dates.txt
- Video upload dates range from 20260712 to 20261215, all Tommy T music/karaoke content
- Command was auto-approved after being flagged for shell execution via heredoc

## Concepts
- yt-dlp metadata extraction
- shell script automation
- parallel processing with xargs
- curl image download

## Files
- `/tmp/rj_thumbs/tommyt_avatar.jpg`
- `/tmp/tt_dates.sh`
- `/tmp/tt_dates.txt`
- `/tmp/tommyt_channel.txt`

_Importance: 5 · Confidence: 1_
