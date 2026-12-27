---
type: file_write
title: Failed to write download_playlist.sh to /home/davec/.local/bin
description: write_file tool returned mkdir: /home/davec: Operation not supported
resource: agentmemory://observation/obs_mxyqxpg0_f23d2d1638ed
tags: ["file write failure", "yt-dlp", "ffmpeg audio extraction", "bash script deployment", "permission denied", "file_write"]
timestamp: 2026-12-22T13:35:19.824772+00:00
source: agentmemory
session_id: local-2cf268e04aa79db0956f9630425cdc8698e7206129cee31f2e5b3b827bfff339
importance: 4
confidence: 1
---
# Summary

A write_file call attempted to create /home/davec/.local/bin/download_playlist.sh but failed because the parent directory /home/davec could not be created. No bytes were written and no directories were created. The script content is a bash wrapper around yt-dlp for downloading playlists as audio files with per-playlist output directories and an archive to skip re-downloads.

## Facts
- Tool: write_file
- Target path: /home/davec/.local/bin/download_playlist.sh
- Error message: mkdir: /home/davec: Operation not supported
- Status: error; bytes_written: 0; dirs_created: false
- Duration: 872 ms
- Attempted content: bash script that wraps yt-dlp and ffmpeg to download YouTube/YouTube Music playlists as audio files with archive-based skip logic

## Concepts
- file write failure
- yt-dlp
- ffmpeg audio extraction
- bash script deployment
- permission denied

## Files
- `/home/davec/.local/bin/download_playlist.sh`

_Importance: 4 · Confidence: 1_
