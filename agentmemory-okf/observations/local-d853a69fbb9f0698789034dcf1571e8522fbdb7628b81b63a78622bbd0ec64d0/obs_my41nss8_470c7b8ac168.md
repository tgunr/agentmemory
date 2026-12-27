---
type: CommandRun
title: Explored Apple Music library directory structure
description: Listed top-level files in ~/Music/Music/Music Library.musiclibrary and confirmed sqlite3 availability
resource: agentmemory://observation/obs_my41nss8_470c7b8ac168
tags: ["Apple Music library", "SQLite database", "macOS Music app", "music library database structure", "commandrun"]
timestamp: 2026-12-26T06:34:24.248673+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 5
confidence: 1
---
# Summary

Ran a find command to enumerate files within the Apple Music library bundle and verified sqlite3 is installed. The library contains multiple SQLite databases and a plist that likely store track metadata, play counts, and library configuration, making them candidates for programmatic access.

## Facts
- Apple Music library located at ~/Music/Music/Music Library.musiclibrary
- Contains SQLite databases: Application.musicdb, Library.musicdb, Library Preferences.musicdb
- Contains plist: Preferences.plist; data files: Queue.dat, History.dat, Extras.itdb, Genius.itdb, sentinel
- sqlite3 binary available at /usr/bin/sqlite3
- Command completed successfully with exit code 0

## Concepts
- Apple Music library
- SQLite database
- macOS Music app
- music library database structure

## Files
- `~/Music/Music/Music Library.musiclibrary`
- `~/Music/Music/Music Library.musiclibrary/Library.musicdb`
- `~/Music/Music/Music Library.musiclibrary/Application.musicdb`
- `~/Music/Music/Music Library.musiclibrary/Library Preferences.musicdb`
- `~/Music/Music/Music Library.musiclibrary/Preferences.plist`
- `/usr/bin/sqlite3`

_Importance: 5 · Confidence: 1_
