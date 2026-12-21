---
type: CommandRun
title: SQLite query against macOS Messages chat.db
description: Terminal extracted message history for four handles from 2026-03-14 onward
resource: agentmemory://observation/obs_mu5nebwj_fbfa8ec4271d
tags: ["SQLite", "Messages database", "chat.db", "RCS", "SMS", "Mac absolute time conversion", "commandrun"]
timestamp: 2026-09-17T14:51:50.848649+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 5
confidence: 1
---
# Summary

A terminal command ran sqlite3 against the macOS Messages database chat.db to extract message history for four specific handles starting March 14, 2026. Timestamps were converted from Mac absolute time to local time, and results were ordered chronologically showing a mix of RCS and SMS messages sent and received. The output was truncated in the tool response.

## Facts
- Command queried /Users/davec/Library/Messages/chat.db using sqlite3, joining message m and handle h tables
- Selected columns: m.ROWID, local_time (converted from Mac absolute time via date/1000000000 + 978307200), h.id, h.service, m.is_from_me, m.text
- Filtered to handle ROWIDs 1989, 1996, 1501, 1388 and local_time >= 2026-03-14, ordered by m.date ASC
- Output covers messages from 2026-03-14 through at least 2026-05-23; services observed are RCS and SMS
- Handle +193****0481 dominates results; +193****2406 appears once on 2026-04-14
- is_from_me values are 1 (sent) and 0 (received); tool output was truncated

## Concepts
- SQLite
- Messages database
- chat.db
- RCS
- SMS
- Mac absolute time conversion

## Files
- `/Users/davec/Library/Messages/chat.db`

_Importance: 5 · Confidence: 1_
