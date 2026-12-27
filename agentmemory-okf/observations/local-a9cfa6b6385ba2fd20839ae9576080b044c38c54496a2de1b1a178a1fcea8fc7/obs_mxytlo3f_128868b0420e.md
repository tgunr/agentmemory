---
type: CommandRun
title: Plex SQLite metadata_items schema query failed
description: Sudo sqlite3 readonly query against Plex library DB; thumb_url column does not exist
resource: agentmemory://observation/obs_mxytlo3f_128868b0420e
tags: ["SQLite database schema inspection", "Plex Media Server metadata_items table", "sudo privilege escalation", "commandrun"]
timestamp: 2026-12-22T14:49:57.051855+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the Plex Media Server library SQLite database to check the metadata_items schema and find tracks with thumbnails. The schema inspection succeeded, revealing user_thumb_url/user_art_url columns but no thumb_url column, causing the subsequent SELECT to fail with "no such column: thumb_url". The command was auto-approved despite being flagged for sudo privilege escalation.

## Facts
- Command ran for 1267ms and exited with code 1 (is_error: true)
- Target database path: /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- PRAGMA table_info(metadata_items) returned columns: parent_id, title, title_sort, original_title, user_thumb_url, user_art_url, edition_title, user_square_art_url
- SELECT thumb_url failed with error: "no such column: thumb_url"
- Command was flagged for sudo combined-flag privilege escalation and auto-approved by smart approval

## Concepts
- SQLite database schema inspection
- Plex Media Server metadata_items table
- sudo privilege escalation

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 4 · Confidence: 1_
