---
type: FileRead
title: Read session transfer script
description: examining transfer_session.py for session migration logic
resource: agentmemory://observation/obs_mtcmnb4p_bcd6afb9db0a
tags: ["SQLite migration", "session transfer", "profile management", "schema mapping", "fileread"]
timestamp: 2026-08-28T07:25:31.029999+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 4
confidence: 1
---
# Summary

The user read the `transfer_session.py` utility to understand how Hermes handles session migration between different user profiles. The script facilitates moving session metadata and message history by querying SQLite databases and mapping columns to handle potential schema differences.

## Facts
- The script transfers sessions and messages between Hermes profiles.
- Profiles are stored in SQLite databases (`state.db`).
- Global/default profiles are located at `~/.hermes/state.db`.
- Specific profiles are located at `~/.hermes/profiles/{profile_name}/state.db`.
- The script uses `PRAGMA table_info` to dynamically map columns between source and target schemas.

## Concepts
- SQLite migration
- session transfer
- profile management
- schema mapping

## Files
- `/Users/davec/.hermes/skills/rare/session-transfer/scripts/transfer_session.py`

_Importance: 4 · Confidence: 1_
