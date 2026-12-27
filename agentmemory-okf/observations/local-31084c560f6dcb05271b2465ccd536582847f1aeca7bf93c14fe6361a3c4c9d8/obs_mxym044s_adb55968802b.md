---
type: CommandRun
title: YouTube Music playlist extracted with yt-dlp
description: Extracted 118 tracks from playlist OLAK5uy_mXzjpnNAyJgeZeTE6brW7QM13NfUzm0vU
resource: agentmemory://observation/obs_mxym044s_adb55968802b
tags: ["yt-dlp", "YouTube Music playlist extraction", "flat-playlist", "commandrun"]
timestamp: 2026-12-22T11:17:14.092504+00:00
source: agentmemory
session_id: local-31084c560f6dcb05271b2465ccd536582847f1aeca7bf93c14fe6361a3c4c9d8
importance: 5
confidence: 1
---
# Summary

A terminal command used yt-dlp in flat-playlist mode to extract metadata from a YouTube Music playlist, successfully retrieving 118 track entries with their IDs, titles, and durations into /tmp/pl_list.txt. The playlist title "Top songs" was confirmed, and the local media directory /Volumes/alpha/media/newmusic was verified as accessible, setting up for subsequent media download organization.

## Facts
- Command used yt-dlp --flat-playlist to print index|id|title|duration for each playlist item
- 118 tracks extracted and saved to /tmp/pl_list.txt
- First track: 001|xuDVjp0WYGI|Storm in my heart|160
- Playlist title detected: Top songs
- YouTube Music URL redirected to https://www.youtube.com/playlist?list=OLAK5uy_mXzjpnNAyJgeZeTE6brW7QM13NfUzm0vU
- Command exit code: 0, no errors
- Target directory /Volumes/alpha/media/newmusic exists and is writable (.write-test present)

## Concepts
- yt-dlp
- YouTube Music playlist extraction
- flat-playlist

## Files
- `/tmp/pl_list.txt`
- `/tmp/pl_err.txt`
- `/Volumes/alpha/media/newmusic`

_Importance: 5 · Confidence: 1_
