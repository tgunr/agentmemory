---
type: CommandRun
title: lsof inspection of Apple Music process file handles
description: Checked open files for PIDs 34799 and 34825 under Music and Volumes/alpha paths
resource: agentmemory://observation/obs_my23izcg_ce09bd0e14ef
tags: ["lsof", "Apple Music library", "open file descriptors", "/Users/davec/Music", "/Volumes/alpha", "commandrun"]
timestamp: 2026-12-24T21:51:06.352445+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 5
confidence: 1
---
# Summary

Inspected open file descriptors for two Apple Music-related processes to see which library database files and iTunes media directories they keep open. Both processes actively reference the Music Library (.musiclibrary) and the /Volumes/alpha/media/itunes media tree, confirming live access to local music catalog data.

## Facts
- Ran lsof -p 34799 and -p 34825 filtered for /Users/davec/Music and /Volumes/alpha
- PID 34799 holds open Extras.itdb, Genius.itdb and directory handles under /Volumes/alpha/media/itunes/Music
- PID 34825 holds open Library.musicdb and MusicCatalogData.db (db, -wal, -shm) in the Music Library
- Command exit_code 0, is_error false, duration 205 ms

## Concepts
- lsof
- Apple Music library
- open file descriptors
- /Users/davec/Music
- /Volumes/alpha

## Files
- `/Users/davec/Music/Music/Music Library.musiclibrary`
- `/Volumes/alpha/media/itunes/Music`

_Importance: 5 · Confidence: 1_
