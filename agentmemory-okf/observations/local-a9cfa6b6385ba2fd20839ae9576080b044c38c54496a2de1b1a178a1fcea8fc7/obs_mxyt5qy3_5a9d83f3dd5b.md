---
type: CommandRun
title: YouTube Music metadata extraction via yt-dlp
description: Ran in /tmp, extracted playlist and single video metadata from music.youtube.com
resource: agentmemory://observation/obs_mxyt5qy3_5a9d83f3dd5b
tags: ["yt-dlp", "YouTube Music metadata extraction", "JavaScript runtime warning", "commandrun"]
timestamp: 2026-12-22T14:37:34.251132+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal command used yt-dlp to extract metadata from a YouTube Music playlist and a single video. The playlist "Top songs" contains 118 tracks with no uploader info, and the video "Storm in my heart" by "Rockin' Jukebox, constantin marius iulian" was retrieved with its thumbnail URL. The operation completed successfully (exit code 0) though yt-dlp warned about missing JavaScript runtime for YouTube extraction.

## Facts
- Command used yt-dlp with --flat-playlist to extract playlist fields: title, uploader, uploader_id, count
- Playlist URL: https://music.youtube.com/playlist?list=OLAK5uy_mXzjpnNAyJgeZeTE6brW7QM13NfUzm0vU
- Playlist metadata output: Top songs|NA|NA|118 (repeated 5 times via tail -5)
- Single video URL: https://music.youtube.com/watch?v=xuDVjp0WYGI
- Video metadata output: Storm in my heart|Rockin' Jukebox, constantin marius iulian|Rockin' Jukebox, constantin marius iulian|Storm in my heart|https://i.ytimg.com/vi_webp/xuDVjp0WYGI/maxresdefault.webp
- Warning issued: no supported JavaScript runtime found; deno is default; some formats may be missing
- Command exit code: 0, duration: 3853ms, no error

## Concepts
- yt-dlp
- YouTube Music metadata extraction
- JavaScript runtime warning

## Files
- `/tmp`

_Importance: 5 · Confidence: 1_
