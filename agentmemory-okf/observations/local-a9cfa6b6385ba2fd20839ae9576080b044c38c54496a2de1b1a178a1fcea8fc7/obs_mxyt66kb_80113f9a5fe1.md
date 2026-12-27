---
type: CommandRun
title: Explored Apple Music library and cache files on macOS
description: Terminal command inspecting Music Library.musicdb and ~/Library/Caches/com.apple.Music
resource: agentmemory://observation/obs_mxyt66kb_80113f9a5fe1
tags: ["Apple Music library database", "macOS Library caches", "WebKit NetworkCache", "SQLite database files", "Música de Apple biblioteca", "commandrun"]
timestamp: 2026-12-22T14:37:54.491638+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the Apple Music application's library database and cache directories on a macOS user account. It confirmed the existence of Library.musicdb and discovered WebKit NetworkCache resources, AlternativeService SQLite files, and an empty MusicUIArtworkCache directory. This matters for understanding where the Music app stores its local database and cached artwork/network data.

## Facts
- Command ran successfully with status ok and no error, duration 20090ms
- Library.musicdb file located at /Users/davec/Music/Music/Music Library.musiclibrary/Library.musicdb, identified as data
- MusicUIArtworkCache directory exists but contains no files (total 0)
- WebKit NetworkCache under ~/Library/Caches/com.apple.Music contains multiple cached resources and blob files
- AlternativeService SQLite database files (sqlite-shm, sqlite-wal) present in WebKit cache
- Find command searched ~/Library maxdepth 4 for Music-related jpg files

## Concepts
- Apple Music library database
- macOS Library caches
- WebKit NetworkCache
- SQLite database files
- Música de Apple biblioteca

## Files
- `/Users/davec/Music/Music/Music Library.musiclibrary/Library.musicdb`
- `/Users/davec/Library/Caches/com.apple.Music/MusicUIArtworkCache/fsCachedData/`
- `/Users/davec/Library/Caches/com.apple.Music/WebKit/AlternativeServices/AlternativeService.sqlite-shm`
- `/Users/davec/Library/Caches/com.apple.Music/WebKit/AlternativeServices/AlternativeService.sqlite-wal`
- `/Users/davec/Library/Caches/com.apple.Music/WebKit/NetworkCache/Version 17/Records/`

_Importance: 4 · Confidence: 1_
