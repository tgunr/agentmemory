---
type: CommandRun
title: Inspect Apple Music library prefs and catalog_song DB via SSH
description: SSH to mini.local; list Music Library.musiclibrary Preferences and query MusicCatalogData.db
resource: agentmemory://observation/obs_my1ip713_bc6fba8f85f8
tags: ["MusicKit", "Apple Music library", "SQLite catalog_song table", "downloaded_catalog_data", "SSH", "JSON metadata", "genres", "commandrun"]
timestamp: 2026-12-24T12:08:04.311206+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 3
confidence: 1
---
# Summary

An SSH command on mini.local inspected the Apple Music library Preferences directory and queried the MusicKit downloaded catalog SQLite table catalog_song. The first song row (id 207930104) contains nested JSON with genre and audio-analysis metadata, confirming the database is accessible and populated. This is useful background for parsing or mapping MusicKit catalog data.

## Facts
- SSH command to mini.local completed successfully with no error.
- The Music Library.musiclibrary/Preferences directory contains History.dat (3,859,990 bytes) and Queue.dat (69,135,163 bytes), both dated Dec 24.
- sqlite3 queried com.apple.MusicKit/downloaded_catalog_data/MusicCatalogData.db table catalog_song; the first row has song id 207930104, numeric values 46 and 1, epoch-like timestamps 819883775.76567495 and 819797375.37063897, value 0, timestamp 819797375.77585304, an empty text field, and JSON metadata.
- The JSON metadata includes genres Pop (14), Music (34), Rock (21), Singer/Songwriter (1160), and Adult Alternative (1144), plus an audio-analysis endpoint /v1/catalog/us/songs/207930104/audio-analysis.
- Command output was truncated after the initial JSON blob from catalog_song.

## Concepts
- MusicKit
- Apple Music library
- SQLite catalog_song table
- downloaded_catalog_data
- SSH
- JSON metadata
- genres

## Files
- `$HOME/Music/Music/Music Library.musiclibrary/Preferences/History.dat`
- `$HOME/Music/Music/Music Library.musiclibrary/Preferences/Queue.dat`
- `$HOME/Music/Music/Music Library.musiclibrary/com.apple.MusicKit/downloaded_catalog_data/MusicCatalogData.db`

_Importance: 3 · Confidence: 1_
