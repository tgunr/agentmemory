---
type: CommandRun
title: SQLite inspection of Apple Music Library failed
description: Attempted to query Library.musicdb but received 'file is not a database'
resource: agentmemory://observation/obs_mxyt5a5q_f25b3792711b
tags: ["SQLite database inspection", "Apple Music library", "Python sqlite3 module", "read-only database access", "commandrun"]
timestamp: 2026-12-22T14:37:12.494241+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A Python script attempted to inspect an Apple Music Library SQLite database at /Users/davec/Music/Music/Music Library.musiclibrary/Library.musicdb, listing tables and columns for item, item_extra, album, artist, and artwork. The file is not a valid SQLite database, so the inspection failed with 'file is not a database'. The terminal command itself succeeded (exit 0), but the intended schema discovery did not occur.

## Facts
- Tool: terminal, command ran python3 heredoc script
- Database path: /Users/davec/Music/Music/Music Library.musiclibrary/Library.musicdb
- Script opened DB read-only via URI mode=ro and listed tables, targeting item, item_extra, album, artist, artwork
- Output: 'file is not a database', exit_code 0, no tool error
- Command was auto-approved by a saved 'always' approval for script execution via heredoc

## Concepts
- SQLite database inspection
- Apple Music library
- Python sqlite3 module
- read-only database access

## Files
- `/Users/davec/Music/Music/Music Library.musiclibrary/Library.musicdb`

_Importance: 4 · Confidence: 1_
