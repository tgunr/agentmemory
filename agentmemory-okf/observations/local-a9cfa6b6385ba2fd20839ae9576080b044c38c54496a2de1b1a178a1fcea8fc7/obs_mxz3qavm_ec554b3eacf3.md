---
type: file_write
title: Write Plex database diagnostic script
description: /tmp/diag16.sh — SQLite queries against Plex library DB
resource: agentmemory://observation/obs_mxz3qavm_ec554b3eacf3
tags: ["SQLite database diagnostics", "Plex Media Server library DB", "metadata_items", "taggings", "file_write"]
timestamp: 2026-12-22T19:33:29.362705+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A diagnostic bash script was created to query the Plex Media Server SQLite library database. It inspects album metadata, taggings, and GUID patterns to troubleshoot metadata organization issues, particularly around albums titled "Classic Country" and specific item IDs.

## Facts
- Script written to /tmp/diag16.sh (1692 bytes, verified)
- Target DB: /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- Queries metadata_items, taggings, and tags tables using readonly sqlite3 with sudo
- Investigates albums titled "Classic Country%", items 43140/43141/22960/22961, artist 1601, albums 1574/1589
- Write operation completed successfully with no errors

## Concepts
- SQLite database diagnostics
- Plex Media Server library DB
- metadata_items
- taggings

## Files
- `/tmp/diag16.sh`

_Importance: 4 · Confidence: 1_
