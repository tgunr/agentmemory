---
type: CommandRun
title: Queried Apple Messages chat.db for RCS/SMS messages
description: Python script extracted 20 messages from SQLite database after March 14, 2026
resource: agentmemory://observation/obs_mu5oagf7_3f759cc13ece
tags: ["SQLite database query", "Apple Messages chat.db", "attributedBody rich message parsing", "RCS SMS messaging", "Apple epoch timestamp conversion", "commandrun"]
timestamp: 2026-09-17T15:16:49.694373+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 5
confidence: 1
---
# Summary

A Python script queried the local Apple Messages SQLite database to inspect recent RCS and SMS conversations with a specific contact. Despite empty text fields, the attributedBody column contains substantial data, suggesting rich message content such as reactions, tapbacks, or formatted messages that aren't captured in the plain text column.

## Facts
- DB_PATH: /Users/davec/Library/Messages/chat.db
- Query joined message m and handle h tables, filtered by handle ROWIDs (1989,1996,1501,1388) and date >= Apple epoch cutoff for 2026-03-14
- 20 rows returned, LIMIT 20, ordered by m.date ASC
- All returned messages belong to handle +193****0481 (partially masked phone number)
- Service mix: RCS and SMS
- All rows have text_len=0 but attributedBody lengths range from ~103 to ~1068 bytes
- from_me alternates between 0 (received) and 1 (sent)
- Date range in output: 2026-03-14 to 2026-03-26
- exit_code: 0, no errors

## Concepts
- SQLite database query
- Apple Messages chat.db
- attributedBody rich message parsing
- RCS SMS messaging
- Apple epoch timestamp conversion

## Files
- `/Users/davec/Library/Messages/chat.db`

_Importance: 5 · Confidence: 1_
