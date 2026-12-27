---
type: CommandRun
title: Query Hermes session state database
description: sqlite3 SELECT on /Users/davec/.hermes/state.db for four session IDs
resource: agentmemory://observation/obs_mun3zcry_77d17cf6529d
tags: ["SQLite database query", "Hermes session state", "sessions table", "commandrun"]
timestamp: 2026-09-29T20:08:10.603496+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 2
confidence: 1
---
# Summary

Ran an sqlite3 query against /Users/davec/.hermes/state.db to retrieve session metadata for four specific session IDs. The query returned id, profile_name, title, formatted started_at, and message_count for each session, all using the default profile. The command executed successfully with exit code 0 and no errors.

## Facts
- Queried sessions table for IDs: 20260828_120911_c41db6, 20260828_103628_84228a, 20260804_142737_5ff3c4, 20260827_101104_eb3618
- Session 20260804_142737_5ff3c4 titled "Rename profile and create computer projects", started 2026-08-04 19:30:06, 171 messages
- Session 20260827_101104_eb3618 titled "Find project folder location", started 2026-08-27 15:11:34, 32 messages
- Session 20260828_103628_84228a titled "Show gateway switching on mini.local", started 2026-08-28 15:36:28, 142 messages
- Session 20260828_120911_c41db6 titled "Show gateway switching on mini.local #2", started 2026-08-28 17:09:11, 213 messages
- All sessions use "default" profile_name
- Command exit code was 0 with no error

## Concepts
- SQLite database query
- Hermes session state
- sessions table

## Files
- `/Users/davec/.hermes/state.db`

_Importance: 2 · Confidence: 1_
