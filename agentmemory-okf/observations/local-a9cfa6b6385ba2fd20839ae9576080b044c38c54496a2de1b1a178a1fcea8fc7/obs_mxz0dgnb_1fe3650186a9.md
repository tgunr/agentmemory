---
type: CommandRun
title: SQLite query fails: missing leaf_count column in Plex database
description: post_tool_call hook output for terminal command
resource: agentmemory://observation/obs_mxz0dgnb_1fe3650186a9
tags: ["SQLite database schema", "Plex Media Server metadata_items table", "leaf_count column", "commandrun"]
timestamp: 2026-12-22T17:59:31.463767+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A read-only SQLite query against the Plex Media Server library database failed because the column leaf_count does not exist on metadata_items. The query was attempting to identify albums with a single track where leaf_count differs from 1, but the schema lacks that column, causing a prepare error and exit code 1.

## Facts
- Command: sudo sqlite3 -readonly -separator tab against com.plexapp.plugins.library.db
- Error: "in prepare, no such column: a.leaf_count" at the first query checking leaf_count<>1
- Exit code: 1, status: error, duration: 1304ms
- Command was flagged for sudo combined-flag privilege escalation and auto-approved by smart approval
- Tool call ID: call_d3296a4abcbebad8e1407177, task ID: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7

## Concepts
- SQLite database schema
- Plex Media Server metadata_items table
- leaf_count column

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
