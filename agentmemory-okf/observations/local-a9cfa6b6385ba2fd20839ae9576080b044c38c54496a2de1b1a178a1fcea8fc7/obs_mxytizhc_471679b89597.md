---
type: CommandRun
title: Fetched YouTube upload dates and metadata for 118 videos
description: Ran /tmp/rj_dates.sh using yt-dlp to extract upload_date, title, artist, channel from video IDs in /tmp/pl_list.txt
resource: agentmemory://observation/obs_mxytizhc_471679b89597
tags: ["yt-dlp metadata extraction", "parallel shell processing with xargs", "YouTube upload date scraping", "commandrun"]
timestamp: 2026-12-22T14:47:51.840909+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A bash script was created at /tmp/rj_dates.sh that extracts YouTube video IDs from /tmp/pl_list.txt and uses yt-dlp with 6 parallel workers to fetch upload dates, titles, artists, and channels for each video. The command ran successfully, processing 118 videos and saving results to /tmp/rj_dates.txt. The output shows Rockin' Jukebox videos with upload dates from April to June 2026.

## Facts
- Script /tmp/rj_dates.sh created via heredoc and executed with timeout 280s (tool timeout 300s)
- 118 video entries processed from /tmp/pl_list.txt using xargs -P 6 parallel workers
- Output written to /tmp/rj_dates.txt in pipe-delimited format: id|upload_date|title|artist|channel
- Sample entries show Rockin' Jukebox content with upload dates ranging from April to June 2026
- Command completed successfully with exit_code 0 and duration 44642ms
- Command was flagged for shell execution via heredoc and auto-approved by smart approval

## Concepts
- yt-dlp metadata extraction
- parallel shell processing with xargs
- YouTube upload date scraping

## Files
- `/tmp/rj_dates.sh`
- `/tmp/pl_list.txt`
- `/tmp/rj_dates.txt`

_Importance: 5 · Confidence: 1_
