---
type: CommandRun
title: Restructured Rockin Jukebox music files into Plex album layout
description: Ran Python script to organize 118 singles into individual album folders with cover art
resource: agentmemory://observation/obs_mxyvv27y_ecd16e6d4e1f
tags: ["Plex media library organization", "batch file restructuring", "music metadata manifest", "ファイル整理", "commandrun"]
timestamp: 2026-12-22T15:53:14.494187+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A Python script was created and executed to reorganize Rockin Jukebox singles from flat .mp3 files into Plex-compatible Artist/Album layout. Each of the 118 songs was moved into its own title-named directory with its corresponding cover art copied as cover.jpg. The operation succeeded, leaving no loose files and creating 118 directories containing 236 total files (118 audio files + 118 cover images).

## Facts
- Script written to /home/davec/.hermes/cache/scratch/rj_restructure.py
- Source directory: /alpha/media/music/Rockin Jukebox containing 118 .mp3 files
- Manifest loaded from /tmp/rj_manifest.json mapping files to titles and indices
- Cover images sourced from /tmp/rj_covers using zero-padded index naming (e.g., 001.jpg)
- Each song moved into its own folder named by song title, with cover.jpg placed alongside
- Result: 0 loose files left, 118 directories created, 236 files inside directories
- Command completed with exit code 0 and no errors

## Concepts
- Plex media library organization
- batch file restructuring
- music metadata manifest
- ファイル整理

## Files
- `/home/davec/.hermes/cache/scratch/rj_restructure.py`
- `/alpha/media/music/Rockin Jukebox`
- `/tmp/rj_manifest.json`
- `/tmp/rj_covers`

_Importance: 5 · Confidence: 1_
