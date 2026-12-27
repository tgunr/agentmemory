---
type: FileRead
title: Read download_playlist.sh utility script
description: Bash wrapper around yt-dlp for downloading YouTube playlists as audio
resource: agentmemory://observation/obs_mxz0x19b_482a169d13ce
tags: ["yt-dlp", "YouTube audio download", "bash utility script", "ffmpeg audio extraction", "fileread"]
timestamp: 2026-12-22T18:14:44.639916+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 3
confidence: 1
---
# Summary

The user read a personal utility script that downloads YouTube/YouTube Music playlists as full-length audio via yt-dlp. It wraps common flags (audio extraction, retries, archive-based dedup) and writes into a structured per-playlist directory under a configurable output root. No modifications were made.

## Facts
- Script location: /home/davec/.local/bin/download_playlist.sh
- Usage: download_playlist.sh <PLAYLIST_URL> [OUTPUT_DIR] [AUDIO_FORMAT]
- Defaults: OUTPUT_DIR=/Volumes/alpha/media/newmusic, AUDIO_FORMAT=mp3
- Requires yt-dlp (resolved via YTDLP env or common paths) and ffmpeg
- Files saved as OUTPUT_DIR/<playlist_title>/NN - <title>.<ext>
- Download archive at OUTPUT_DIR/.archive.txt enables skip-on-rerun
- yt-dlp flags include -x audio extraction, --audio-quality 0, retries 10, sleep-requests 1, --no-overwrites

## Concepts
- yt-dlp
- YouTube audio download
- bash utility script
- ffmpeg audio extraction

## Files
- `/home/davec/.local/bin/download_playlist.sh`

_Importance: 3 · Confidence: 1_
