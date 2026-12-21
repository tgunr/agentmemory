---
type: CommandRun
title: SQLite query on macOS Messages database returned no results
description: Queried chat.db for messages tied to handle ROWID 1501
resource: agentmemory://observation/obs_mu5neore_b166e1ba8793
tags: ["SQLite query", "macOS Messages database", "chat.db", "handle_id", "commandrun"]
timestamp: 2026-09-17T14:52:07.509038+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 4
confidence: 1
---
# Summary

Ran a read-only sqlite3 query against the macOS Messages chat database to retrieve all messages associated with handle ROWID 1501. The query completed successfully but returned zero rows, indicating either the handle ID does not exist or has no associated messages in the database.

## Facts
- Database path: /Users/davec/Library/Messages/chat.db
- Query joined message m and handle h tables on m.handle_id = h.ROWID
- Filtered results where h.ROWID = 1501, ordered by m.date ASC
- Selected columns: m.ROWID, local_time (converted from macOS absolute time), h.id, h.service, m.is_from_me, m.text
- Date conversion used: datetime((m.date / 1000000000) + 978307200, 'unixepoch', 'localtime')
- Output was empty; no matching messages found for handle ROWID 1501
- Exit code 0, no error reported

## Concepts
- SQLite query
- macOS Messages database
- chat.db
- handle_id

## Files
- `/Users/davec/Library/Messages/chat.db`

_Importance: 4 · Confidence: 1_
