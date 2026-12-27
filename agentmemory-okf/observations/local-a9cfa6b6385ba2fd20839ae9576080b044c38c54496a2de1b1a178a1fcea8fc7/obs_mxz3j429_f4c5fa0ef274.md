---
type: file_write
title: Wrote Plex database diagnostic script to /tmp/diag14.sh
description: Bash script inspecting Plex Media Server SQLite library database schema and row 22960
resource: agentmemory://observation/obs_mxz3j429_f4c5fa0ef274
tags: ["Plex Media Server", "SQLite database diagnostics", "metadata_items table", "file_write"]
timestamp: 2026-12-22T19:27:53.937357+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 3
confidence: 1
---
# Summary

A diagnostic bash script was written to /tmp/diag14.sh to inspect the Plex Media Server library SQLite database. It dumps the metadata_items schema, selected columns for row id 22960, and columns matching tags/artist/parent/index patterns. The file was successfully created and verified.

## Facts
- File path: /tmp/diag14.sh
- Bytes written: 772, verified: true, dirs created: true
- Target DB: /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- Script queries metadata_items table columns and row id=22960 via readonly sudo sqlite3
- Tool: write_file, status ok, duration 788 ms

## Concepts
- Plex Media Server
- SQLite database diagnostics
- metadata_items table

## Files
- `/tmp/diag14.sh`

_Importance: 3 · Confidence: 1_
