---
type: CommandRun
title: Inspect Apple Music Library database on mini.local
description: SSH command checked magic bytes, sqlite tables, and file type of Library.musicdb
resource: agentmemory://observation/obs_my1h5kij_e7519f1d56fd
tags: ["Apple Music library", "Music Library.musiclibrary", "Library.musicdb", "database inspection", "SSH remote command", "hex dump", "file format identification", "commandrun"]
timestamp: 2026-12-24T11:24:49.051088+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 4
confidence: 1
---
# Summary

A diagnostic terminal command was executed over SSH to inspect the structure of an Apple Music Library database file. The hex dump reveals an "hfma" header with version 1.7.0.161, but sqlite3 cannot list tables and file identifies it as generic data, suggesting a proprietary or non-standard binary format rather than a readable SQLite database.

## Facts
- Ran via SSH on mini.local targeting ~/Music/Music/Music Library.musiclibrary/Library.musicdb
- Hex dump of first 32 bytes shows magic "hfma" and version string "1.7.0.161"
- sqlite3 .tables returned no output; file command reports Library.musicdb as generic "data"
- Command completed successfully with exit_code 0 and no error after 776ms

## Concepts
- Apple Music library
- Music Library.musiclibrary
- Library.musicdb
- database inspection
- SSH remote command
- hex dump
- file format identification

## Files
- `~/Music/Music/Music Library.musiclibrary/Library.musicdb`

_Importance: 4 · Confidence: 1_
