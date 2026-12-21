---
type: CommandRun
title: Inspect active Hermes sessions across default/ai/cc profiles
description: Read-only sqlite3 query of ~/.hermes state DBs to list sessions with NULL ended_at
resource: agentmemory://observation/obs_mtcn2pt2_7811d9f7741b
tags: ["sqlite3", "sessions table", "Hermes agent profiles", "active session tracking", "commandrun"]
timestamp: 2026-08-28T07:37:29.889711+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 2
confidence: 1
---
# Summary

A diagnostic command inspected which Hermes sessions remain open across the default, ai, and cc profiles. It confirmed the session store layout and that the default profile holds a long history of unended sessions, including recurring cron jobs, though output was truncated before the ai and cc profiles were displayed. This establishes how to locate active session context for follow-up work.

## Facts
- Script queries three SQLite DBs: /Users/davec/.hermes/state.db (default), /Users/davec/.hermes/profiles/ai/state.db (ai), /Users/davec/.hermes/profiles/cc/state.db (cc).
- Query used: SELECT id, title, started_at FROM sessions WHERE ended_at IS NULL ORDER BY started_at DESC.
- Default profile returned many open sessions including 'do you have a file/folder organization skill' (20260828_023019_aa3940), 'Review /session-transfer skill', 'Find project folder location', 'Assess ollama 8B 14B performance impact', and several cron_* entries; the printed output was truncated partway through the listing.
- Session IDs use timestamp formats like 20260828_023019_aa3940 plus cron_ prefixed recurring-job IDs; most recent rows carry titles while older entries frequently have NULL titles.

## Concepts
- sqlite3
- sessions table
- Hermes agent profiles
- active session tracking

## Files
- `/Users/davec/.hermes/state.db`
- `/Users/davec/.hermes/profiles/ai/state.db`
- `/Users/davec/.hermes/profiles/cc/state.db`

_Importance: 2 · Confidence: 1_
