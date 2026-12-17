---
type: file_edit
title: Update session-consolidation documentation
description: Patching SKILL.md with session import instructions
resource: agentmemory://observation/obs_mti6tbf7_e3f5b0058a2c
tags: ["session migration", "SQLite triggers", "idempotent import", "Full Text Search (FTS)", "OKF bundle", "file_edit"]
timestamp: 2026-09-01T04:48:54.544827+00:00
source: agentmemory
session_id: 20260831_233730_47a379
importance: 5
confidence: 1
---
# Summary

The SKILL.md file for the 'session-consolidation' skill was updated to include technical documentation for importing OKF bundle conversations into the Hermes session database. This provides users with the necessary CLI commands and API constraints for session migration.

## Facts
- New tool `scripts/write_okf_sessions.py` allows importing OKF bundles into Hermes `state.db`.
- Imported sessions are marked as `archived=1` and use the format `<source>__<session_id>` for idempotency.
- Requires `--source claude` if the bundle contains Hermes/Kilo docs to prevent duplicates.
- Uses `SessionDB API` from `~/.hermes/hermes-agent` (create_session, append_message, etc.).
- FTS (Full Text Search) is automatically synchronized via SQLite triggers.

## Concepts
- session migration
- SQLite triggers
- idempotent import
- Full Text Search (FTS)
- OKF bundle

## Files
- `~/.hermes/skills/session-consolidation/SKILL.md`
- `~/.hermes/skills/session-consolidation/scripts/write_okf_sessions.py`

_Importance: 5 · Confidence: 1_
