---
type: CommandRun
title: Query chat.db for specific contact handle
description: Searching SQLite messages database for email/id matches
resource: agentmemory://observation/obs_mu075fvv_6baa31fd451e
tags: ["SQLite", "macOS chat.db schema", "SMS service mapping", "commandrun"]
timestamp: 2026-09-13T19:18:11.367751+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 5
confidence: 0.9
---
# Summary

The user executed a SQL query against the macOS Messages database to identify the rowid and service type for a specific contact ID. This allows for further querying of message threads associated with 'loveharder217806@gmail.com'.

## Facts
- Command: sqlite3 ~/Library/Messages/chat.db "SELECT rowid, id, service FROM handle WHERE id = 'loveharder217806@gmail.com' OR id LIKE '%loveharder217806%';"
- Result: rowid 1501, id 'loveharder217806@gmail.com', service 'SMS'

## Concepts
- SQLite
- macOS chat.db schema
- SMS service mapping

## Files
- `~/Library/Messages/chat.db`

_Importance: 5 · Confidence: 0.9_
