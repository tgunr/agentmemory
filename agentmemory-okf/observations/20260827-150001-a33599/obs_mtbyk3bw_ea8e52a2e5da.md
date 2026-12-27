---
type: FileRead
title: Session transfer script viewed via skill_view
description: scripts/transfer_session.py named session-transfer
resource: agentmemory://observation/obs_mtbyk3bw_ea8e52a2e5da
tags: ["SQLite database migration", "session transfer", "Hermes profiles", "fileread"]
timestamp: 2026-08-27T20:11:10.171016+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 4
confidence: 1
---
# Summary

The agent inspected the session-transfer skill defined in scripts/transfer_session.py. The Python utility migrates a session and its messages from a source Hermes profile database to a target profile database using sqlite3, with duplicate prevention and JSON column handling.

## Facts
- Script transfers sessions and messages between Hermes profile SQLite databases
- Default/global DB path: ~/.hermes/state.db; named profiles: ~/.hermes/profiles/{profile}/state.db
- Reads sessions and messages tables from source, inserts into target preserving column mapping
- JSON columns model_config and handoff_state default None to json.dumps({})
- Aborts if session ID already exists in target database
- Usage: python transfer_session.py <session_id> [source_profile] [target_profile]

## Concepts
- SQLite database migration
- session transfer
- Hermes profiles

## Files
- `scripts/transfer_session.py`

_Importance: 4 · Confidence: 1_
