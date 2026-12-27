---
type: discovery
title: newmusic directory empty; .archive.txt tracks 118 YouTube IDs
description: Music download workflow staging area
resource: agentmemory://observation/obs_mxyslymd_6706dd831c06
tags: ["yt-dlp", "music archive", "YouTube playlist download", "discovery"]
timestamp: 2026-12-22T14:22:11.077601+00:00
source: agentmemory
session_id: local-2cf268e04aa79db0956f9630425cdc8698e7206129cee31f2e5b3b827bfff339
importance: 4
confidence: 1
---
# Summary

The newmusic staging directory contains only an archive manifest of 118 YouTube video IDs, suggesting downloaded tracks may have been moved elsewhere or the download is pending. The media library has a large music directory (3059 entries) and several related files in /tmp indicating an active yt-dlp playlist verification workflow.

## Facts
- /Volumes/alpha/media/newmusic/ is empty except for .archive.txt (118 lines)
- .archive.txt format: "youtube <video_id>" per line (e.g., youtube xuDVjp0WYGI)
- /Volumes/alpha/media/music/ exists with 3059 subdirectories
- /tmp contains verify_playlist.out, verify_playlist.sh, and ytdlp_playlist.log (219KB)

## Concepts
- yt-dlp
- music archive
- YouTube playlist download

## Files
- `/Volumes/alpha/media/newmusic/.archive.txt`
- `/tmp/verify_playlist.sh`
- `/tmp/ytdlp_playlist.log`

_Importance: 4 · Confidence: 1_
