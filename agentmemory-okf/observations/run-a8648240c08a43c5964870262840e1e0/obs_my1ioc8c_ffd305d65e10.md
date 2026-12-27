---
type: CommandRun
title: Inspect MusicCatalogData.db schema on mini.local
description: SSH command checked the SQLite file and listed its tables.
resource: agentmemory://observation/obs_my1ioc8c_ffd305d65e10
tags: ["SQLite", "sqlite3 .tables", "database schema inspection", "Apple MusicKit downloaded catalog data", "commandrun"]
timestamp: 2026-12-24T12:07:24.396777+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 3
confidence: 1
---
# Summary

A terminal command over SSH to mini.local inspected MusicCatalogData.db and listed its tables. The file is a SQLite 3.x database with user version 110 and contains catalog_song and properties tables. This establishes the schema entry point for further catalog queries.

## Facts
- Command ran on mini.local in $HOME/Music/Music/Music Library.musiclibrary/com.apple.MusicKit/downloaded_catalog_data.
- MusicCatalogData.db was identified as a SQLite 3.x database with user version 110 and SQLite version 3054000.
- The database has 110 pages, 5 free pages, UTF-8 encoding, and sqlite3 .tables reported catalog_song and properties tables.

## Concepts
- SQLite
- sqlite3 .tables
- database schema inspection
- Apple MusicKit downloaded catalog data

## Files
- `mini.local:$HOME/Music/Music/Music Library.musiclibrary/com.apple.MusicKit/downloaded_catalog_data/MusicCatalogData.db`

_Importance: 3 · Confidence: 1_
