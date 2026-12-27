---
type: CommandRun
title: Inspected YouTube playlist download temp files
description: Verified playlist download status and temp artifacts in /tmp
resource: agentmemory://observation/obs_mxyt5g78_7cd3b86cb708
tags: ["yt-dlp playlist download", "playlist verification", "YouTube Music redirect", "commandrun"]
timestamp: 2026-12-22T14:37:20.324129+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A terminal command inspected temporary files from a yt-dlp playlist download. The verification confirms 118 mp3 files were downloaded with durations matching expected values, and the log shows the playlist was redirected from YouTube Music to standard YouTube before extraction.

## Facts
- Command listed and previewed /tmp/pl_list.txt, /tmp/pl_err.txt, /tmp/verify_playlist.out, /tmp/verify_playlist.sh, /tmp/ytdlp_playlist.log
- Playlist "Top songs" contains 118 items; 118 mp3 files downloaded
- pl_list.txt format: index|video_id|title|expected_duration_seconds (30 entries shown)
- verify_playlist.out reports mp3 count: 118, non-mp3 entries: Top songs, with per-file duration/size/codec checks matching expected values
- pl_err.txt contains warning: YouTube Music not directly supported, redirected to https://www.youtube.com/playlist?list=OLAK5uy_mXzjpnNAyJgeZeTE6brW7QM13NfUzm0vU
- ytdlp_playlist.log shows playlist extraction, archive skip for first video (xuDVjp0WYGI), and download progress

## Concepts
- yt-dlp playlist download
- playlist verification
- YouTube Music redirect

## Files
- `/tmp/pl_list.txt`
- `/tmp/pl_err.txt`
- `/tmp/verify_playlist.out`
- `/tmp/verify_playlist.sh`
- `/tmp/ytdlp_playlist.log`

_Importance: 4 · Confidence: 1_
