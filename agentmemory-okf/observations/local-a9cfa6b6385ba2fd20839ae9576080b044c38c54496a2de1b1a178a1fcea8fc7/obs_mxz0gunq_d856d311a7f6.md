---
type: CommandRun
title: Query Plex database for single-track album files
description: SQLite extraction from Plex Media Server music library
resource: agentmemory://observation/obs_mxz0gunq_d856d311a7f6
tags: ["SQLite query", "Plex Media Server library database", "music library metadata", "single-track albums", "TSV export", "commandrun"]
timestamp: 2026-12-22T18:02:09.590067+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

The agent executed a SQLite query against the Plex Media Server library database to enumerate all single-track albums in the music library section, exporting artist, album, track title, and media file path as TSV to /tmp/single_track_albums_files.tsv. The query returned 1347 rows and completed successfully in 5.55 seconds using read-only sudo access.

## Facts
- Query identified 1347 single-track albums in music library section 6
- Results written as tab-separated values to /tmp/single_track_albums_files.tsv
- Database path: /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- Command ran via sudo sqlite3 -readonly, duration 5550ms, exit code 0
- Output columns: artist title, album title, track title, media file path

## Concepts
- SQLite query
- Plex Media Server library database
- music library metadata
- single-track albums
- TSV export

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`
- `/tmp/single_track_albums_files.tsv`

_Importance: 4 · Confidence: 1_
