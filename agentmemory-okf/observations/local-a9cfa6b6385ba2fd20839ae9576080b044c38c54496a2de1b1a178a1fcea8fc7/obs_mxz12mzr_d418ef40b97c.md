---
type: file_write
title: Write Plex track export script
description: Created /tmp/export_plex_tracks.sh to dump Plex library tracks to TSV
resource: agentmemory://observation/obs_mxz12mzr_d418ef40b97c
tags: ["SQLite database query", "Plex Media Server", "bash script", "metadata export", "file_write"]
timestamp: 2026-12-22T18:19:06.087094+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A bash script was written to /tmp/export_plex_tracks.sh that reads the Plex Media Server library database in read-only mode and exports all tracks from library section 6 to a tab-separated file. The script joins track metadata with their parent sections and artists, includes file paths via media_items/media_parts, and writes results ordered by artist, section, and title. This matters as a data extraction utility for Plex library metadata.

## Facts
- Tool: write_file; path: /tmp/export_plex_tracks.sh; bytes_written: 825; verified: true
- Script targets Plex SQLite database: /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- Query selects metadata_type=10 tracks from library_section_id=6, joined with parent sections (type 9) and artists (type 8)
- Output is tab-separated to /tmp/plex_all_tracks.tsv with errors to /tmp/plex_all_tracks.err
- Results ordered by artist, section, and track title using NOCASE collation

## Concepts
- SQLite database query
- Plex Media Server
- bash script
- metadata export

## Files
- `/tmp/export_plex_tracks.sh`

_Importance: 4 · Confidence: 1_
