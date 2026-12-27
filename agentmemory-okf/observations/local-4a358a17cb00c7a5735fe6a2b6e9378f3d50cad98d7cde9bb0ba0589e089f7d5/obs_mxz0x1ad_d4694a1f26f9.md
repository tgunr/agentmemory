---
type: FileRead
title: Read yt-dlp playlist download log
description: Log for YouTube Music "Top songs" playlist download
resource: agentmemory://observation/obs_mxz0x1ad_d4694a1f26f9
tags: ["yt-dlp", "playlist download", "download archive deduplication", "YouTube Music", "fileread"]
timestamp: 2026-12-22T18:14:44.677777+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 2
confidence: 1
---
# Summary

A log file from a yt-dlp run downloading a 118-item YouTube Music playlist named "Top songs" was read. Every item encountered was already present in the download archive, so nothing new was downloaded. The output was truncated mid-listing.

## Facts
- Read file /home/davec/.hermes/cache/scratch/ytdlp_playlist.SW6Xwo.log successfully in 63ms
- Playlist URL: https://music.youtube.com/playlist?list=OLAK5uy_mXzjpnNAyJgeZeTE6brW7QM13NfUzm0vU ("Top songs")
- YouTube Music redirected to https://www.youtube.com/playlist?list=OLAK5uy_mXzjpnNAyJgeZeTE6brW7QM13NfUzm0vU
- Playlist contains 118 items; all listed entries already recorded in the download archive (skipped)
- Log output was truncated partway through item listing

## Concepts
- yt-dlp
- playlist download
- download archive deduplication
- YouTube Music

## Files
- `/home/davec/.hermes/cache/scratch/ytdlp_playlist.SW6Xwo.log`

_Importance: 2 · Confidence: 1_
