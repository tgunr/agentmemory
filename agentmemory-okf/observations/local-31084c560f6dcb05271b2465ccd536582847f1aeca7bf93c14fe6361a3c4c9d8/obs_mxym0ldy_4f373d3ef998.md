---
type: CommandRun
title: yt-dlp fetched first track from YouTube Music playlist
description: Playlist OLAK5uy_mXzjpnNAyJgeZeTE6brW7QM13NfUzm0vU, item 1 only
resource: agentmemory://observation/obs_mxym0ldy_4f373d3ef998
tags: ["yt-dlp", "YouTube Music playlist download", "audio extraction MP3", "commandrun"]
timestamp: 2026-12-22T11:17:36.454110+00:00
source: agentmemory
session_id: local-31084c560f6dcb05271b2465ccd536582847f1aeca7bf93c14fe6361a3c4c9d8
importance: 4
confidence: 1
---
# Summary

yt-dlp was invoked to download only the first item of a YouTube Music playlist as high-quality MP3 into /Volumes/alpha/media/newmusic/. YouTube Music is unsupported directly, so it redirected to the equivalent YouTube playlist; the first track "Storm in my heart" (160s) was identified and the run completed successfully.

## Facts
- Command: yt-dlp -x --audio-format mp3 --audio-quality 0, --playlist-items 1, --no-playlist, output to /Volumes/alpha/media/newmusic/%(playlist_title)s/
- YouTube Music not directly supported; redirected to https://www.youtube.com/playlist?list=OLAK5uy_mXzjpnNAyJgeZeTE6brW7QM13NfUzm0vU
- First track: index 1, title "Storm in my heart", duration 160 seconds
- Download archive: /Volumes/alpha/media/newmusic/.archive.txt
- Exit code 0, no error

## Concepts
- yt-dlp
- YouTube Music playlist download
- audio extraction MP3

## Files
- `/Volumes/alpha/media/newmusic/.archive.txt`

_Importance: 4 · Confidence: 1_
