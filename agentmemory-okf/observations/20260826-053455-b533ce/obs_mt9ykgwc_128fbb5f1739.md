---
type: FileRead
title: Read Hermes session transfer script
description: Inspected a Python CLI for moving sessions between Hermes profile SQLite databases
resource: agentmemory://observation/obs_mt9ykgwc_128fbb5f1739
tags: ["Hermes session transfer", "SQLite schema mapping", "Python CLI", "profile databases", "fileread"]
timestamp: 2026-08-26T10:35:55.401067+00:00
source: agentmemory
session_id: 20260826_053455_b533ce
importance: 4
confidence: 1
---
# Summary

Read the Hermes session transfer script to understand how sessions and messages move between profile SQLite databases. It resolves profile paths, validates source and target databases, and copies session/message rows while accounting for schema differences. This is useful for reproducing or auditing cross-profile session transfers.

## Facts
- File path is /Users/davec/.hermes/skills/rare/session-transfer/scripts/transfer_session.py.
- The script is a Python 3 CLI that transfers a Hermes session and its messages between profiles using sqlite3.
- Usage is python transfer_session.py <session_id> [source_profile] [target_profile], with examples moving default/global to cc, work to cc, and default/global to work.
- get_db_path maps default, global, or global-db to ~/.hermes/state.db; other profiles resolve to ~/.hermes/profiles/<profile>/state.db.
- transfer_session(session_id, source="default", target="cc", verify=True) validates source and target DB paths, fetches the session by id and its messages ordered by id, checks the target session is absent, then maps source columns to target schema for insertion.
- The read output was truncated during JSON-related column mapping/insertion logic.

## Concepts
- Hermes session transfer
- SQLite schema mapping
- Python CLI
- profile databases

## Files
- `/Users/davec/.hermes/skills/rare/session-transfer/scripts/transfer_session.py`

_Importance: 4 · Confidence: 1_
