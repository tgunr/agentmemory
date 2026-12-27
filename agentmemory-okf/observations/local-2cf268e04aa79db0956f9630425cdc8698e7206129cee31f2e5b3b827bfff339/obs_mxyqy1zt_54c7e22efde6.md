---
type: CommandRun
title: Verified download_playlist.sh help and syntax
description: Ran chmod +x, bash -n, and --help on the playlist downloader script
resource: agentmemory://observation/obs_mxyqy1zt_54c7e22efde6
tags: ["shell script", "YouTube playlist downloader", "bash syntax check", "download archive", "commandrun"]
timestamp: 2026-12-22T13:35:36.089167+00:00
source: agentmemory
session_id: local-2cf268e04aa79db0956f9630425cdc8698e7206129cee31f2e5b3b827bfff339
importance: 4
confidence: 1
---
# Summary

The terminal command made download_playlist.sh executable, validated its bash syntax, and printed its help text. The script downloads YouTube/YouTube Music playlists as full-length audio files, supports multiple formats with mp3 as default, writes to /Volumes/alpha/media/newmusic by default, organizes files as NN - title.ext inside a playlist folder, and uses an .archive.txt file to avoid re-downloading existing tracks. It completed successfully with exit code 0.

## Facts
- Script path: /home/davec/.local/bin/download_playlist.sh
- Command: chmod +x, bash -n syntax check, then --help; exit code 0
- Usage: download_playlist.sh <PLAYLIST_URL> [OUTPUT_DIR] [AUDIO_FORMAT]
- Default OUTPUT_DIR: /Volumes/alpha/media/newmusic
- Supported AUDIO_FORMAT: mp3, m4a, opus, flac; default mp3
- Output layout: OUTPUT_DIR/<playlist_title>/NN - <title>.<ext>
- Download archive: OUTPUT_DIR/.archive.txt skips already-downloaded tracks
- Supports (music.)youtube.com playlist, watch, or video URLs

## Concepts
- shell script
- YouTube playlist downloader
- bash syntax check
- download archive

## Files
- `/home/davec/.local/bin/download_playlist.sh`

_Importance: 4 · Confidence: 1_
