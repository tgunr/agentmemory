---
type: FileRead
title: Read playlist download helper script
description: Local Bash script for yt-dlp playlist audio downloads
resource: agentmemory://observation/obs_mxz1l3rb_f782cbae5609
tags: ["yt-dlp", "YouTube Music playlist download", "Bash script automation", "ffmpeg audio extraction", "download archive resumability", "fileread"]
timestamp: 2026-12-22T18:33:27.623538+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 2
confidence: 1
---
# Summary

The agent read a local Bash helper that downloads YouTube or YouTube Music playlists and videos as audio files using yt-dlp and ffmpeg. The script defines default paths and formats, filename and archive conventions for resumable downloads, and dependency or writability checks. This is useful for understanding and reusing the playlist automation behavior.

## Facts
- Read a 72-line, 2205-byte Bash script at /home/davec/.local/bin/download_playlist.sh.
- The script downloads YouTube or YouTube Music playlists, watch pages, or videos as full-length audio using yt-dlp and ffmpeg.
- Usage takes a playlist or video URL as the first argument, optional output directory defaulting to /Volumes/alpha/media/newmusic, and optional audio format defaulting to mp3.
- Files are written under OUTPUT_DIR/playlist_title/NN - title.extension with a zero-padded playlist index; the download archive is OUTPUT_DIR/.archive.txt and enables skipping already-downloaded tracks.
- Re-running skips completed tracks unless the archive is deleted or a new output directory is used to force a re-download.
- The script checks for yt-dlp and ffmpeg, exits 127 if missing, searches several yt-dlp locations including $HOME/.local/bin/yt-dlp, /usr/local/bin/yt-dlp, and /opt/homebrew/bin/yt-dlp, and verifies the output directory exists, is creatable, and is writable.
- The yt-dlp invocation extracts audio with --audio-quality 0, ignores errors, disables simulate, sleeps 1 second between requests, uses 10 retries and 10 fragment retries, does not overwrite, sets a filename template, and writes a download archive.
- It logs to a temporary mktemp file, prints yt-dlp exit code and archive entry count, and exits with the yt-dlp return code.

## Concepts
- yt-dlp
- YouTube Music playlist download
- Bash script automation
- ffmpeg audio extraction
- download archive resumability

## Files
- `/home/davec/.local/bin/download_playlist.sh`

_Importance: 2 · Confidence: 1_
