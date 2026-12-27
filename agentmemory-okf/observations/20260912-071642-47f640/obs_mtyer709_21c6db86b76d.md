---
type: CommandRun
title: Queried Hermes session state and active leases
description: Inspected state.db and active_sessions.json; final datetime.now call failed due to missing import
resource: agentmemory://observation/obs_mtyer709_21c6db86b76d
tags: ["SQLite", "Hermes sessions", "session leases", "token usage", "commandrun"]
timestamp: 2026-09-12T13:15:31.253276+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

The code retrieved two live lease entries and the top non-archived non-cron sessions from Hermes state.db. It exposed message counts, token usage, and last activity for the active sessions, but the final timestamp print failed because the datetime module was not imported.

## Facts
- active_sessions.json contains 2 lease entries, both with pid 78956 and track_liveness true
- Leased session IDs are 20260911_132154_aa1192 and 20260912_071642_47f640
- Most recent non-archived non-cron session is 20260912_071642_47f640: model kilo-auto/efficient, provider kilocode, 238 messages, 314850 input tokens, 53396 output tokens, last activity 2026-09-12 08:14:59
- Other active leased session is 20260911_132154_aa1192: model kilo-auto/balanced, 12 messages, 71870 input tokens, 6162 output tokens, last activity 2026-09-12 07:00:33
- The script failed with AttributeError because datetime was not imported before calling datetime.now()

## Concepts
- SQLite
- Hermes sessions
- session leases
- token usage

## Files
- `/Users/davec/.hermes/state.db`
- `/Users/davec/.hermes/runtime/active_sessions.json`

_Importance: 4 · Confidence: 1_
