---
type: Error
title: Terminal command blocked by lifecycle guard: Plex DB exceeds 1 MiB scan limit
description: Post-tool-call hook output showing error status
resource: agentmemory://observation/obs_mxz0ockc_24121647ee34
tags: ["lifecycle guard scan limit", "1 MiB file scan budget", "sqlite3 readonly query", "Plex Media Server library database", "error"]
timestamp: 2026-12-22T18:07:59.388985+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A read-only sqlite3 inspection command targeting the Plex Media Server library database was blocked by the gateway's lifecycle guard. The guard requires any referenced script/file to be a regular text file under 1 MiB, but the Plex database binary exceeds that size, preventing the command from running inside the gateway process. The command intended to gather album/track statistics for library section 6 and cross-check a local CSV scratch file.

## Facts
- Tool: terminal, command attempted sudo sqlite3 -readonly against /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- Error: lifecycle guard blocked execution because referenced database file exceeds 1 MiB script scan limit; no gateway lifecycle command detected but file must be scannable text under 1 MiB
- Intended SQL queries counted albums (metadata_type=9) and tracks (metadata_type=10) in library_section_id=6, including single-track and zero-track album counts
- Command also planned to verify row count and unique count of /home/davec/.hermes/cache/scratch/plex_single_track_albums.csv via cut/sort/wc
- Exit code: 1, duration: 70 ms, status: error

## Concepts
- lifecycle guard scan limit
- 1 MiB file scan budget
- sqlite3 readonly query
- Plex Media Server library database

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`
- `/home/davec/.hermes/cache/scratch/plex_single_track_albums.csv`

_Importance: 5 · Confidence: 1_
