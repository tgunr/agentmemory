---
type: CommandRun
title: SQLite query on macOS Messages database
description: Extracted RCS messages from chat.db for handles 1501 and 1388 since 2026-03-14
resource: agentmemory://observation/obs_mu5neir6_9c574e7213ef
tags: ["sqlite3", "Messages database", "chat.db", "RCS service", "timestamp conversion", "commandrun"]
timestamp: 2026-09-17T14:51:59.728080+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 3
confidence: 1
---
# Summary

Ran a read-only sqlite3 query against the local Messages chat database to retrieve RCS messages from two specific handles after March 14, 2026. The query converted Apple's absolute timestamp to local datetime and returned a single empty-text message received via RCS service. This matters as it inspects personal messaging data stored in the system's chat database.

## Facts
- Queried /Users/davec/Library/Messages/chat.db using sqlite3
- Filtered message rows joined to handle ROWIDs 1501 and 1388
- Date filter applied: local_time >= 2026-03-14
- Returned one row: ROWID 30054, local_time 2026-04-14 07:47:06
- Handle +193****2406, service RCS, is_from_me 0, text empty
- Command exited with code 0 and no error

## Concepts
- sqlite3
- Messages database
- chat.db
- RCS service
- timestamp conversion

## Files
- `/Users/davec/Library/Messages/chat.db`

_Importance: 3 · Confidence: 1_
