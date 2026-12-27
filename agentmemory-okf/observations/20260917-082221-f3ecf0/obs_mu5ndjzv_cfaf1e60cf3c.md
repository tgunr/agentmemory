---
type: CommandRun
title: SQLite query on Apple Messages chat.db for message stats
description: Queried message counts and date ranges by handle for ROWIDs 1989, 1996, 1501, 1388
resource: agentmemory://observation/obs_mu5ndjzv_cfaf1e60cf3c
tags: ["sqlite3", "Apple Messages chat.db", "Mac absolute time conversion", "commandrun"]
timestamp: 2026-09-17T14:51:14.681415+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 4
confidence: 1
---
# Summary

Ran a read-only sqlite3 query against the local Apple Messages database to summarize message volume and date ranges per handle. The output revealed two RCS conversations and one SMS conversation under one masked phone number, plus a small RCS thread under another number, helping understand messaging activity patterns without writing any data.

## Facts
- Database path: /Users/davec/Library/Messages/chat.db
- Query converted Mac absolute time using date/1000000000 + 978307200 unixepoch localtime
- Joined message and handle tables on m.handle_id = h.ROWID
- Four handle ROWIDs queried: 1989, 1996, 1501, 1388; only three returned results
- Handle +193****0481 RCS: 292 messages from 2026-03-14 16:04:05 to 2026-09-16 11:52:30
- Handle +193****0481 SMS: 84 messages from 2026-03-21 07:56:57 to 2026-08-21 08:28:33
- Handle +193****2406 RCS: 2 messages from 2026-01-25 15:52:54 to 2026-04-14 07:47:06
- Command exit code: 0, no error

## Concepts
- sqlite3
- Apple Messages chat.db
- Mac absolute time conversion

## Files
- `/Users/davec/Library/Messages/chat.db`

_Importance: 4 · Confidence: 1_
