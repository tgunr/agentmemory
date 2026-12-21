---
type: CommandRun
title: sqlite3 query on Messages database returned empty results
description: Queried iMessage chat.db for handles 1989, 1996, 1501, 1388 since 2026-03-14
resource: agentmemory://observation/obs_mu5ne5iw_20cf811601d1
tags: ["sqlite3", "macOS Messages database", "iMessage query", "Mac absolute time epoch conversion", "commandrun"]
timestamp: 2026-09-17T14:51:42.581037+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 3
confidence: 1
---
# Summary

A sqlite3 command was executed against the macOS Messages database to retrieve iMessage/SMS conversations from four specific contact handles since March 14, 2026. The query converted Mac absolute time (nanoseconds since 2001-01-01) to local datetime and joined message with handle tables. The command completed successfully but returned zero rows, indicating no messages exist for those handles in the specified timeframe.

## Facts
- Command: sqlite3 on /Users/davec/Library/Messages/chat.db
- Selected ROWID, local_time, handle, service, is_from_me, text from message joined with handle
- Filtered handles by ROWID IN (1989, 1996, 1501, 1388)
- Date filter: m.date >= (strftime('%s','2026-03-14') + 978307200) * 1000000000 (Mac absolute time epoch)
- Ordered by m.date ASC
- Exit code: 0, output: empty, no errors
- No matching messages were found for the specified handles and date range

## Concepts
- sqlite3
- macOS Messages database
- iMessage query
- Mac absolute time epoch conversion

## Files
- `/Users/davec/Library/Messages/chat.db`

_Importance: 3 · Confidence: 1_
