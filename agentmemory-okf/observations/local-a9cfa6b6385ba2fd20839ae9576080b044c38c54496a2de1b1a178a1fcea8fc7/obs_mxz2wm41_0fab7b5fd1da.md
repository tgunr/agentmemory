---
type: file_write
title: Wrote Plex diagnostic script to investigate library mismatch
description: /tmp/diag_mismatch_fix.sh — queries Plex DB section 6, albums, mounts, and refresh endpoints
resource: agentmemory://observation/obs_mxz2wm41_0fab7b5fd1da
tags: ["Plex Media Server", "SQLite database inspection", "media library mismatch debugging", "force refresh", "file_write"]
timestamp: 2026-12-22T19:10:24.241363+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A diagnostic bash script was written to troubleshoot a Plex media library mismatch issue. It inspects the database metadata for section 6, two specific albums, artist GUIDs, mount points, and scanner availability, and triggers force-refreshes on two albums to compare behavior. The script also aggregates file paths of 6394 tracks to identify potential path/mount inconsistencies.

## Facts
- Wrote /tmp/diag_mismatch_fix.sh (1839 bytes, verified)
- Script reads Plex library DB at /var/lib/plexmediaserver/.../com.plexapp.plugins.library.db in readonly mode
- Queries library_sections row for id=6 (name, agent, scanner, type, language, scanned_at, updated_at)
- Queries section_settings for library_section_id=6
- Queries metadata_items for album id 22960 and artist id 1601 (guid, parent_id, updated_at)
- Checks mounts filtered for 'alpha' or 'media'
- Tests force-refresh via curl on album 2260256 (Rockin Jukebox) and album 22960 with 60s timeout
- Verifies Plex Media Scanner binary at /usr/lib/plexmediaserver/Plex Media Scanner
- Queries top 20 folder paths of 6394 TDN tracks under artist id 1601 for path distribution analysis

## Concepts
- Plex Media Server
- SQLite database inspection
- media library mismatch debugging
- force refresh

## Files
- `/tmp/diag_mismatch_fix.sh`

_Importance: 4 · Confidence: 1_
