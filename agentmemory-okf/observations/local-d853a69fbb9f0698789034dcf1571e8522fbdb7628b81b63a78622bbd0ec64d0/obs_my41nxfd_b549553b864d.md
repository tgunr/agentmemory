---
type: CommandRun
title: Extracted Apple Music library databases to /tmp/hermes-music
description: Copied Library.musicdb and related .musicdb files from the Music Library.musiclibrary bundle
resource: agentmemory://observation/obs_my41nxfd_b549553b864d
tags: ["Apple Music library database", "SQLite database inspection", "commandrun"]
timestamp: 2026-12-26T06:34:30.265343+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 4
confidence: 1
---
# Summary

Extracted Apple Music library SQLite databases by copying .musicdb files from the Music Library.musiclibrary bundle to a temp directory and inspecting them with sqlite3. The operation completed successfully with no errors, making the music library database available for further analysis.

## Facts
- Copied Library.musicdb (16,279,187 bytes), Application.musicdb (356 bytes), and Library Preferences.musicdb (1,328 bytes) to /tmp/hermes-music/
- Source path: $HOME/Music/Music/Music Library.musiclibrary/Library.musicdb
- Ran sqlite3 .tables query against /tmp/hermes-music/Library.musicdb; command exited with code 0
- Directory listing confirmed all three database files are present in /tmp/hermes-music

## Concepts
- Apple Music library database
- SQLite database inspection

## Files
- `/tmp/hermes-music/Library.musicdb`
- `/tmp/hermes-music/Application.musicdb`
- `/tmp/hermes-music/Library Preferences.musicdb`

_Importance: 4 · Confidence: 1_
