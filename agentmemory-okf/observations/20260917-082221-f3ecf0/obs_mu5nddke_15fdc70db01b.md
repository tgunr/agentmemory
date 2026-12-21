---
type: CommandRun
title: SQLite query on iMessage chat.db returned no results
description: Queried Messages database for specific handles since 2026-03-14
resource: agentmemory://observation/obs_mu5nddke_15fdc70db01b
tags: ["SQLite database", "iMessage chat.db", "Apple timestamp epoch conversion", "macOS Messages", "commandrun"]
timestamp: 2026-09-17T14:51:06.349348+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 4
confidence: 1
---
# Summary

Ran a sqlite3 query against the macOS iMessage chat database to retrieve messages from four specific conversation handles since March 14, 2026. The command completed successfully (exit code 0) but returned no results, indicating no messages from those handles exist in the database after that date.

## Facts
- Database path: /Users/davec/Library/Messages/chat.db
- Filtered handle ROWIDs: 1989, 1996, 1501, 1388
- Date filter: messages on or after 2026-03-14 (Apple epoch offset 978307200 applied)
- Query selected ROWID, text, local_time, handle, service, is_from_me
- Output was empty — no matching messages found
- Exit code 0, no error; command executed successfully but returned zero rows

## Concepts
- SQLite database
- iMessage chat.db
- Apple timestamp epoch conversion
- macOS Messages

## Files
- `/Users/davec/Library/Messages/chat.db`

_Importance: 4 · Confidence: 1_
