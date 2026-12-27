---
type: FileRead
title: Read yt-dlp playlist download log
description: Log from a YouTube Music playlist download attempt
resource: agentmemory://observation/obs_mxz0x1d7_3e0d45fb170a
tags: ["yt-dlp", "YouTube Music playlist download", "audio extraction MP3", "JavaScript runtime warning", "fileread"]
timestamp: 2026-12-22T18:14:44.779437+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 3
confidence: 1
---
# Summary

Read a yt-dlp log capturing the start of a 118-item YouTube Music "Top songs" playlist download. Items are being fetched as webm audio (format 251) and converted to MP3 in /tmp/pltest_out/Top songs/. A recurring warning indicates no JavaScript runtime (deno) is available, which may limit format availability.

## Facts
- Log file path: /home/davec/.hermes/cache/scratch/ytdlp_playlist.MnLQjX.log
- Source playlist: https://music.youtube.com/playlist?list=OLAK5uy_mXzjpnNAyJgeZeTE6brW7QM13NfUzm0vU ("Top songs")
- yt-dlp redirected YouTube Music URL to www.youtube.com/playlist equivalent
- Playlist contains 118 items total
- Output directory: /tmp/pltest_out/Top songs/
- Audio extracted to MP3 via [ExtractAudio] (e.g., "01 - Storm in my heart.mp3")
- Warning: no supported JavaScript runtime found; only deno enabled by default; YouTube extraction without JS runtime deprecated
- Format downloaded: 251 (audio); original webm deleted after extraction unless -k passed

## Concepts
- yt-dlp
- YouTube Music playlist download
- audio extraction MP3
- JavaScript runtime warning

## Files
- `/home/davec/.hermes/cache/scratch/ytdlp_playlist.MnLQjX.log`

_Importance: 3 · Confidence: 1_
