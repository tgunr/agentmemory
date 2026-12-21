---
type: Observation
title: Check session SID in target vs source state.db
description: Python sqlite3 diagnostic comparing session 20261002_011838_908e51 across default and cc profile databases
resource: agentmemory://observation/obs_muqliyp3_fa95cb0fe1f0
tags: ["sqlite3", "sessions and messages tables", "profile databases", "cross-profile session lookup", "observation"]
timestamp: 2026-10-02T06:42:37.477556+00:00
source: agentmemory
session_id: 20261002_013907_040a87
importance: 3
confidence: 1
---
# Summary

A Python sqlite3 check was run to determine whether a session's data lives in the default state database or the cc profile database. The result shows the session and its 60 messages exist only in the default database, so any data missing in the cc profile is not a cross-profile copy issue.

## Facts
- Session id 20261002_011838_908e51 exists in /Users/davec/.hermes/state.db: sessions=1, messages=60.
- Same session id is absent from /Users/davec/.hermes/profiles/cc/state.db: sessions=0, messages=0.
- Queries used sqlite3 cursor SELECT COUNT(*) against sessions WHERE id=? and messages WHERE session_id=?.

## Concepts
- sqlite3
- sessions and messages tables
- profile databases
- cross-profile session lookup

## Files
- `/Users/davec/.hermes/state.db`
- `/Users/davec/.hermes/profiles/cc/state.db`

_Importance: 3 · Confidence: 1_
