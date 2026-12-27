---
type: CommandRun
title: yt-dlp download from YouTube Music playlist (1 item)
description: Extracted audio attempt; printed "1 Storm in my heart 160"; no JS runtime warning
resource: agentmemory://observation/obs_mxym0w31_1e848a9af631
tags: ["yt-dlp", "YouTube Music playlist download", "audio extraction mp3", "missing JavaScript runtime deno", "commandrun"]
timestamp: 2026-12-22T11:17:50.317283+00:00
source: agentmemory
session_id: local-31084c560f6dcb05271b2465ccd536582847f1aeca7bf93c14fe6361a3c4c9d8
importance: 5
confidence: 1
---
# Summary

yt-dlp was invoked to download the first item of a YouTube Music playlist as best-quality MP3 into /Volumes/alpha/media/newmusic. It successfully resolved metadata (Storm in my heart, 160s) but warned about missing JS runtime (deno), and the subsequent filesystem check found no downloaded audio file, suggesting the download did not persist as expected.

## Facts
- Command ran yt-dlp -x --audio-format mp3 --audio-quality 0 with --playlist-items 1 on URL https://music.youtube.com/playlist?list=OLAK5uy_mXzjpnNAyJgeZeTE6brW7QM13NfUzm0vU
- YouTube Music redirected to https://www.youtube.com/playlist?list=OLAK5uy_mXzjpnNAyJgeZeTE6brW7QM13NfUzm0vU
- Warning: no supported JavaScript runtime found; deno not installed; extraction without JS runtime deprecated
- Printed entry: playlist_index=1, title="Storm in my heart", duration=160 seconds
- Output template: /Volumes/alpha/media/newmusic/%(playlist_title)s/%(playlist_index)02d - %(title)s.%(ext)s; archive /Volumes/alpha/media/newmusic/.archive.txt
- Exit code 0
- Post-run find of /Volumes/alpha/media/newmusic showed only .write-test; no downloaded mp3 file present

## Concepts
- yt-dlp
- YouTube Music playlist download
- audio extraction mp3
- missing JavaScript runtime deno

## Files
- `/Volumes/alpha/media/newmusic/.archive.txt`
- `/Volumes/alpha/media/newmusic/.write-test`

_Importance: 5 · Confidence: 1_
