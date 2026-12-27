---
type: CommandRun
title: Queryed ~/.hermes/state.db for recent sessions
description: Listed 12 non-archived, non-cron sessions ordered by last_activity desc
resource: agentmemory://observation/obs_mtyeqshf_cc72c03257b9
tags: ["Hermes sessions database", "sqlite3 query", "session activity tracking", "commandrun"]
timestamp: 2026-09-12T13:15:12.369097+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 2
confidence: 1
---
# Summary

Ran a sqlite3 query against the Hermes state database to display the 12 most recently active non-archived sessions, including their model and billing provider. The output shows a mix of kilocode, nous, and custom providers with activity spanning 2026-09-07 through 2026-09-12.

## Facts
- Database queried: ~/.hermes/state.db (sessions table)
- Most recent session: 20260912_071642_47f640 "Build usage meter for..." model kilo-auto/efficient provider kilocode, activity 2026-09-12 08:14:59
- Second: 20260911_132154_aa1192 "French polish vs epoxy" model kilo-auto/balanced provider kilocode, activity 2026-09-12 07:00:33
- Other sessions use kilo-auto/free (kilocode), upstage/solar-pro4:free (nous), Qwen3.5-0.8B-BF16 (custom)
- Query filtered archived=0 and id NOT LIKE 'cron_%', LIMIT 12
- Exit code 0, no errors

## Concepts
- Hermes sessions database
- sqlite3 query
- session activity tracking

## Files
- `~/.hermes/state.db`

_Importance: 2 · Confidence: 1_
