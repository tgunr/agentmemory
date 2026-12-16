---
type: CommandRun
title: Test session-move script functionality
description: Verifying migration of rich sessions between SQLite databases
resource: agentmemory://observation/obs_mtaihhug_f3c573266a61
tags: ["SQLite migration", "FTS (Full Text Search) triggers", "Data integrity verification", "session-move", "commandrun"]
timestamp: 2026-08-26T19:53:28.981906+00:00
source: agentmemory
session_id: 20260826_144317_c5c4b2
importance: 6
confidence: 1
---
# Summary

The user executed a Python script to test moving a large session from a global profile to an AI-specific profile. While the `session-move.py` script reported a successful copy of 3752 messages/FTS rows, the subsequent verification check found no data in the target database, indicating a potential bug in the migration script or database commit logic.

## Facts
- The script targets the session '20260812_035114_7102733d' containing 2283 messages.
- The tool used is `session-move.py` located in `~/.hermes/shared-skills/session-move/`.
- The migration process involves copying messages and Full Text Search (FTS) rows.
- The verification step failed: despite the script reporting success (rc: 0), the target database showed 0 messages and 0 FTS rows.

## Concepts
- SQLite migration
- FTS (Full Text Search) triggers
- Data integrity verification
- session-move

## Files
- `~/.hermes/shared-skills/session-move/session-move.py`
- `~/.hermes/state.db`
- `~/.hermes/profiles/ai/state.db`

_Importance: 6 · Confidence: 1_
