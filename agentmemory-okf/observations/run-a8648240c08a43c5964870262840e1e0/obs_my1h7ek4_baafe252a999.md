---
type: CommandRun
title: SSH command inspects Apple Music caches on mini.local
description: Ran find and ls over ~/Music and ~/Library/Caches/com.apple.Music via SSH
resource: agentmemory://observation/obs_my1h7ek4_baafe252a999
tags: ["Apple Music cache", "macOS Music app", "SSH command execution", "メディアキャッシュ", "commandrun"]
timestamp: 2026-12-24T11:26:14.644182+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 4
confidence: 1
---
# Summary

A terminal command was run over SSH to mini.local to inspect the local Music library and caches. No files matching "train" were found in ~/Music, but the Apple Music cache directory was populated with a SQLite Cache.db, WAL file, fsCachedData folder, and artwork cache directories, indicating the Music app has cached media metadata and artwork locally.

## Facts
- Executed over SSH on host mini.local as user davec (staff group)
- Search for "*train*" under ~/Music returned no results
- ~/Library/Caches/com.apple.Music/ contains Cache.db (6.3 MB), Cache.db-wal (~3 MB), fsCachedData directory, HSTS.plist, MusicUIArtworkCache, and MusicUIVideoArtworkCache
- fsCachedData directory contains 99 entries, last modified Dec 24 05:20
- Command completed successfully with exit code 0 in 631 ms

## Concepts
- Apple Music cache
- macOS Music app
- SSH command execution
- メディアキャッシュ

## Files
- `~/Music`
- `~/Library/Caches/com.apple.Music/Cache.db`
- `~/Library/Caches/com.apple.Music/fsCachedData`
- `~/Library/Caches/com.apple.Music/MusicUIArtworkCache`
- `~/Library/Caches/com.apple.Music/MusicUIVideoArtworkCache`

_Importance: 4 · Confidence: 1_
