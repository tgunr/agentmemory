---
type: CommandRun
title: Plex Media Server database query via sqlite3
description: Inspected library section 6 metadata counts and Three Dog Night entries
resource: agentmemory://observation/obs_my0363mq_c6e5186c3dbb
tags: ["SQLite database query", "Plex Media Server", "metadata_items table", "library section inspection", "commandrun"]
timestamp: 2026-12-23T12:05:33.026751+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the Plex Media Server library database to count metadata items in section 6 and examine the "Three Dog Night" library entry. The query revealed 41,148 tracks and identified duplicate "Three Dog Night" entries (IDs 1573 and 1601), with 6,368 tracks and 740 albums under ID 1601. The shell command was initially flagged for heredoc execution but auto-approved by smart approval.

## Facts
- Queried SQLite database at /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- Library section 6 contains 1620 metadata_type 8 items, 4794 type 9 items, and 41148 type 10 items
- Two entries titled "Three Dog Night" exist with IDs 1573 and 1601
- Under parent ID 1601: 6368 tracks (type 10) and 740 albums (type 9)
- Script executed via bash /tmp/db_state.sh using a heredoc; auto-approved after flagging
- Command completed in 1496ms with exit code 0 and no errors

## Concepts
- SQLite database query
- Plex Media Server
- metadata_items table
- library section inspection

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`
- `/tmp/db_state.sh`

_Importance: 4 · Confidence: 1_
