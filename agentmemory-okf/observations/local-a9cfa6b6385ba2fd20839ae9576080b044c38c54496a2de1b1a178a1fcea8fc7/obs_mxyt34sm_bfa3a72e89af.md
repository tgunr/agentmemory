---
type: CommandRun
title: Explored macOS Apple Music cache directories for artwork files
description: Terminal command listing ~/Library/Caches/ and Music-related cache paths
resource: agentmemory://observation/obs_mxyt34sm_bfa3a72e89af
tags: ["macOS file system", "Apple Music cache", "artwork cache", "SQLite database", "commandrun"]
timestamp: 2026-12-22T14:35:32.230142+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A terminal command was run to locate Apple Music cache and artwork storage on macOS. The output revealed the com.apple.Music cache directory containing a SQLite database and WebKit caches, plus artwork cache directories with UUID-organized fsCachedData folders. No music-related group containers or recently created files were found in standard home locations.

## Facts
- Command searched ~/Library/Caches/ for music and artwork entries, then inspected com.apple.Music directory contents
- Found Cache.db (5,881,856 bytes), Cache.db-shm, and Cache.db-wal in ~/Library/Caches/com.apple.Music/
- Discovered MusicUIVideoArtworkCache and MusicUIArtworkCache subdirectories with fsCachedData folders containing UUID-named cache entries
- WebKit cache subdirectories present under com.apple.Music including NetworkCache, CacheStorage, HSTS, and AlternativeServices
- No group containers matching "music" were found; no recently created music-related files in ~/bin, ~/scripts, or ~/Music
- Command executed successfully with exit code 0 and duration of 234ms

## Concepts
- macOS file system
- Apple Music cache
- artwork cache
- SQLite database

## Files
- `~/Library/Caches/com.apple.Music`
- `~/Library/Caches/com.apple.Music/Cache.db`
- `~/Library/Caches/com.apple.Music/MusicUIVideoArtworkCache`
- `~/Library/Caches/com.apple.Music/MusicUIArtworkCache`

_Importance: 4 · Confidence: 1_
