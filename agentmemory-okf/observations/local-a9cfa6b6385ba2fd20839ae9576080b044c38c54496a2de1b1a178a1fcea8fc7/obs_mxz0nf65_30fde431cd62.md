---
type: CommandRun
title: SQLite query enumerates single-track albums in Plex library
description: Ran read-only SQLite query against Plex Media Server database; output compared to prior export
resource: agentmemory://observation/obs_mxz0nf65_30fde431cd62
tags: ["SQLite query", "Plex Media Server library database", "single-track albums", "TSV export", "commandrun"]
timestamp: 2026-12-22T18:07:16.109107+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A read-only SQLite query was run against the Plex Media Server library database to identify albums containing exactly one track, exporting artist, album, track title, and file path to /tmp/single_track_albums_files2.tsv. The result contained 1347 rows and was diffed against a previous export at /tmp/single_track_albums_files.tsv to verify consistency. The command required sudo and was automatically approved despite being flagged for privilege escalation.

## Facts
- Query executed on /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db using sudo sqlite3 -readonly
- Result: 1347 single-track album entries written to /tmp/single_track_albums_files2.tsv
- Diff compared first 3 columns against /tmp/single_track_albums_files.tsv; no differences shown in head -3 output
- Command duration 2056 ms, exit code 0, no error
- Command was flagged for sudo combined-flag privilege escalation and auto-approved by smart approval
- SQL filters library_section_id=6, album metadata_type=9, track metadata_type=10, exactly one track per album, excludes files containing 'Tommy T'

## Concepts
- SQLite query
- Plex Media Server library database
- single-track albums
- TSV export

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`
- `/tmp/single_track_albums_files2.tsv`
- `/tmp/single_track_albums_files.tsv`

_Importance: 4 · Confidence: 1_
