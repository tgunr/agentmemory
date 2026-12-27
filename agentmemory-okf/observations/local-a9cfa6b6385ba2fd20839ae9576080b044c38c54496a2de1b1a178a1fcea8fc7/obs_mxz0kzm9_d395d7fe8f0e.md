---
type: CommandRun
title: SQLite query on Plex library DB failed: missing grandparent_id column
description: Terminal command run via tool_call_1f22755c89444b0d21075c61
resource: agentmemory://observation/obs_mxz0kzm9_d395d7fe8f0e
tags: ["SQLite", "Plex Media Server database schema", "SQL missing column error", "sudo privilege escalation", "commandrun"]
timestamp: 2026-12-22T18:05:22.641006+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A terminal command executed SQLite queries against the Plex Media Server library database to investigate album 2595 and its related tags, but failed because the metadata_items table has no grandparent_id column. The command exited with code 1 after 1538 ms. The sudo invocation triggered an automatic privilege-escalation approval.

## Facts
- Command: sudo sqlite3 -readonly -separator ' | ' "/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db"
- Error: "no such column: t.grandparent_id" in SELECT t.id, t.title, t.parent_id, t.grandparent_id FROM metadata_items t WHERE t.parent_id=2595
- Exit code: 1, status: error, duration: 1538 ms
- Command was flagged for sudo with combined-flag privilege escalation and auto-approved by smart approval
- Query intended to inspect album 2595, its children, taggings, and tags in Plex Media Server library database

## Concepts
- SQLite
- Plex Media Server database schema
- SQL missing column error
- sudo privilege escalation

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 4 · Confidence: 1_
