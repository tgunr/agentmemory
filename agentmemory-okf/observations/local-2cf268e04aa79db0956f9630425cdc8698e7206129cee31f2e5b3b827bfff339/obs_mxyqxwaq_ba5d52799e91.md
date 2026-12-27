---
type: file_write
title: Created download_playlist.sh for YouTube/YouTube Music playlist audio downloads
description: Utility script wrapping yt-dlp with ffmpeg audio extraction
resource: agentmemory://observation/obs_mxyqxwaq_ba5d52799e91
tags: ["yt-dlp", "audio extraction", "playlist download", "ffmpeg", "bash script", "file_write"]
timestamp: 2026-12-22T13:35:28.706790+00:00
source: agentmemory
session_id: local-2cf268e04aa79db0956f9630425cdc8698e7206129cee31f2e5b3b827bfff339
importance: 6
confidence: 1
---
# Summary

A reusable bash script was created to download YouTube/YouTube Music playlists as full-length audio files. It wraps yt-dlp with ffmpeg extraction, supports mp3/m4a/opus/flac formats, uses an archive file for resumable/skip-already-downloaded behavior, and validates dependencies and output writability before running.

## Facts
- File written to /home/davec/.local/bin/download_playlist.sh (2205 bytes)
- Usage: download_playlist.sh <PLAYLIST_URL> [OUTPUT_DIR] [AUDIO_FORMAT]
- Default output dir: /Volumes/alpha/media/newmusic; default format: mp3
- Uses yt-dlp with -x --audio-format, --audio-quality 0, --ignore-errors, retries 10, sleep-requests 1
- Output layout: OUTPUT_DIR/<playlist_title>/NN - <title>.<ext>
- Download archive at OUTPUT_DIR/.archive.txt skips already-downloaded tracks
- Requires yt-dlp and ffmpeg; YTDLP env var overrides binary path

## Concepts
- yt-dlp
- audio extraction
- playlist download
- ffmpeg
- bash script

## Files
- `/home/davec/.local/bin/download_playlist.sh`

_Importance: 6 · Confidence: 1_
