---
type: file_write
title: Created YouTube playlist audio download script
description: Writes a bash utility at /home/davec/.local/bin/download_playlist.sh
resource: agentmemory://observation/obs_mxz1swhi_6a0fde32ead2
tags: ["yt-dlp", "ffmpeg audio extraction", "YouTube Music playlist download", "download archive deduplication", "bash utility", "file_write"]
timestamp: 2026-12-22T18:39:31.446374+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 4
confidence: 1
---
# Summary

A bash downloader for YouTube playlists was created to fetch playlist audio into a per-playlist directory and use an archive to avoid re-downloading completed tracks. It distinguishes expected unavailable-track skips from genuine download failures so users can rerun safely or diagnose real errors.

## Facts
- Script is a bash tool that downloads YouTube or YouTube Music playlists as full-length audio using yt-dlp and ffmpeg.
- Usage is download_playlist.sh PLAYLIST_URL [OUTPUT_DIR] [AUDIO_FORMAT], with defaults OUTPUT_DIR=/Volumes/alpha/media/newmusic and format mp3.
- Outputs are saved as OUTPUT_DIR/<playlist_title>/NN - <title>.<ext>, and the download archive is OUTPUT_DIR/.archive.txt for skipping already-downloaded tracks.
- yt-dlp is located via YTDLP or common paths and exits 127 if missing; ffmpeg is required and missing ffmpeg exits 127.
- The yt-dlp command uses extraction and conversion (-x), audio quality 0, ignore errors, no overwrite, one-second request sleep, and 10 retries for requests and fragments.
- Unavailable, private, region-blocked, members-only, or age-restricted tracks are skipped and reported without causing a non-zero exit; other real errors cause exit 1 or the yt-dlp exit code.
- The script reports yt-dlp exit code, archive entry counts, already-archived count, unavailable skipped count, and other error count.
- The write reported 3343 bytes written and directory creation.

## Concepts
- yt-dlp
- ffmpeg audio extraction
- YouTube Music playlist download
- download archive deduplication
- bash utility

## Files
- `/home/davec/.local/bin/download_playlist.sh`

_Importance: 4 · Confidence: 1_
