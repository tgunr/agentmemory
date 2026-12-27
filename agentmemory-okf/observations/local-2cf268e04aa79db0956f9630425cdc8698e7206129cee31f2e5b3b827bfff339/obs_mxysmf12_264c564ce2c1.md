---
type: CommandRun
title: Tested yt-dlp flat playlist extraction on YouTube Music playlists
description: First playlist partially fetched; second reported nonexistent
resource: agentmemory://observation/obs_mxysmf12_264c564ce2c1
tags: ["yt-dlp", "YouTube Music", "playlist extraction", "timeout", "nonexistent playlist", "commandrun"]
timestamp: 2026-12-22T14:22:32.342365+00:00
source: agentmemory
session_id: local-2cf268e04aa79db0956f9630425cdc8698e7206129cee31f2e5b3b827bfff339
importance: 4
confidence: 1
---
# Summary

The command checked yt-dlp's ability to enumerate YouTube Music playlists. It successfully began listing the first playlist but hit the configured timeout before completing; the second playlist ID is invalid or nonexistent.

## Facts
- First playlist produced entries: "Top songs|001|Storm in my heart|160", "Top songs|002|Only You Tonight (My Heart Won’t Lie)|277", and "Top songs|003|When I hold you|284".
- The first yt-dlp process timed out after 60 seconds with exit code 120.
- Second playlist ID RDTMAK5uy_nilrsVWxrKskY0ZUpVZ3zpB0u4LwWTVJ4 returned "YouTube said: The playlist does not exist." with exit code 1.

## Concepts
- yt-dlp
- YouTube Music
- playlist extraction
- timeout
- nonexistent playlist

_Importance: 4 · Confidence: 1_
