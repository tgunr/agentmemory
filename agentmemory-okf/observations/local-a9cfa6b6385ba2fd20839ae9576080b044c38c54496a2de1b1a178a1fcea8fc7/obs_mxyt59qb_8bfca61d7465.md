---
type: discovery
title: Discovered yt-dlp playlist download command from prior session
description: session_search for "newmusic playlist download" found a previous task's one-off yt-dlp command
resource: agentmemory://observation/obs_mxyt59qb_8bfca61d7465
tags: ["yt-dlp", "YouTube Music playlist download", "download archive", "session search", "discovery"]
timestamp: 2026-12-22T14:37:11.939268+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A session_search for "newmusic playlist download" surfaced a prior assistant response documenting an ad-hoc yt-dlp command used to download a YouTube Music playlist. Because no persistent script was saved, the exact invocation was reconstructed from the session log so it can be re-run or adapted for other playlist URLs.

## Facts
- session_search tool returned a match from session local-2cf268e04aa79db0956f9630425cdc8698e7206129cee31f2e5b3b827bfff339 dated December 22, 2026
- No saved download script exists; yt-dlp was run as a one-off background command, not from a reusable file
- The yt-dlp command extracted audio as MP3 (quality 0) to /Volumes/alpha/media/newmusic/ with --download-archive pointing to /Volumes/alpha/media/newmusic/.archive.txt
- Source playlist URL: https://music.youtube.com/playlist?list=OLAK5uy_mXzjpnNAyJgeZeTE6brW7QM13NfUzm0vU
- Related files: /tmp/ytdlp_playlist.log (219 KB), /tmp/verify_playlist.sh, /tmp/pl_list.txt, /tmp/pl_err.txt, /tmp/verify_playlist.out, /Volumes/alpha/media/newmusic/.archive.txt (118 entries)

## Concepts
- yt-dlp
- YouTube Music playlist download
- download archive
- session search

## Files
- `/tmp/ytdlp_playlist.log`
- `/tmp/verify_playlist.sh`
- `/tmp/pl_list.txt`
- `/tmp/pl_err.txt`
- `/tmp/verify_playlist.out`
- `/Volumes/alpha/media/newmusic/.archive.txt`

_Importance: 5 · Confidence: 1_
