---
type: file_write
title: Wrote Plex library inspection script to /tmp/inspect_tdn_mismatch.sh
description: Debug script querying Plex SQLite DB for music metadata mismatches
resource: agentmemory://observation/obs_mxz1nzm0_e349b9bd35a1
tags: ["Plex Media Server", "SQLite database inspection", "media library metadata mismatch debugging", "bash diagnostic script", "file_write"]
timestamp: 2026-12-22T18:35:42.216340+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A bash diagnostic script was written to /tmp/inspect_tdn_mismatch.sh to investigate Plex Media Server music library metadata mismatches. It contains readonly sqlite3 queries against the Plex library database comparing album/track metadata (Johnny Horton, Three Dog Night) with local filesystem files, intended to identify discrepancies between the Plex database and actual media files.

## Facts
- Tool: write_file, path: /tmp/inspect_tdn_mismatch.sh
- Bytes written: 1368, dirs_created: true, verified: true, lint skipped
- Script queries /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- SQLite queries target metadata_type 9 (albums) and 10 (tracks) for 'Classic Country Golden 50%' and Three Dog Night (parent_id 1601)
- Script also lists local folder /alpha/media/music/Johnny Horton/Classic Country Golden 50's Vol 1/
- Status: ok, duration 328ms, no error

## Concepts
- Plex Media Server
- SQLite database inspection
- media library metadata mismatch debugging
- bash diagnostic script

## Files
- `/tmp/inspect_tdn_mismatch.sh`

_Importance: 5 · Confidence: 1_
