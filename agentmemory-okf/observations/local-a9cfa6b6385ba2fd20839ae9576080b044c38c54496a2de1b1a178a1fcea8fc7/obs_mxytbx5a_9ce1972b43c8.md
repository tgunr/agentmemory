---
type: CommandRun
title: yt-dlp extraction of Rockin' Jukebox playlist and artist channel
description: Ran in /tmp, duration 40508ms, exit code 0
resource: agentmemory://observation/obs_mxytbx5a_9ce1972b43c8
tags: ["yt-dlp", "YouTube Music playlist scraping", "metadata extraction", "commandrun"]
timestamp: 2026-12-22T14:42:22.222780+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

Executed a yt-dlp command to scrape metadata from a YouTube Music playlist and an artist channel, retrieving song titles, channel IDs, and playlist JSON. The playlist "Top songs" is by Rockin' Jukebox - Topic, and the artist channel features 1950s-60s rock and roll love songs. The command completed successfully in about 40.5 seconds.

## Facts
- YouTube Music playlist OLAK5uy_mXzjpnNAyJgeZeTE6brW7QM13NfUzm0vU belongs to channel "Rockin' Jukebox - Topic" (UCLBV7xvHImmlL3c5VtXAVFw)
- First three playlist tracks: "Storm in my heart", "Only You Tonight (My Heart Won’t Lie)", "When I hold you"
- Artist channel UCTTq7yT-jCuiEZI2Lhr5uKA returned 50s-60s rock and roll song titles
- Playlist full metadata title is "Top songs"; channel_id/uploader fields were null in flat JSON; thumbnails present
- Command was flagged for script execution via -c and auto-approved by a saved "always" approval

## Concepts
- yt-dlp
- YouTube Music playlist scraping
- metadata extraction

## Files
- `/tmp`

_Importance: 5 · Confidence: 1_
