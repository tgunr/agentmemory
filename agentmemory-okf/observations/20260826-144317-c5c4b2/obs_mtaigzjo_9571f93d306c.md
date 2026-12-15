---
type: CommandRun
title: Verify session-move.py logic
description: Testing session relocation and profile remapping via copy mode
resource: agentmemory://observation/obs_mtaigzjo_9571f93d306c
tags: ["session migration", "database remapping", "profile isolation", "SQLite migration", "commandrun"]
timestamp: 2026-08-26T19:53:05.266085+00:00
source: agentmemory
session_id: 20260826_144317_c5c4b2
importance: 6
confidence: 1
---
# Summary

The user executed a validation script to ensure the session migration tool works correctly. The test verified that the `--copy` flag performs a non-destructive migration of session metadata and messages to a target profile database.

## Facts
- The script `session-move.py` was tested against non-existent and existing sessions.
- A test environment was created using a temporary directory and a copy of the global `state.db` to verify the `--copy` flag.
- The test confirmed that sessions can be successfully copied to a different profile (e.g., 'ai') without affecting the source database.
- The script correctly handles profile-based path resolution using the `HERMES_HOME` environment variable.

## Concepts
- session migration
- database remapping
- profile isolation
- SQLite migration

## Files
- `~/.hermes/shared-skills/session-move/session-move.py`
- `~/.hermes/state.db`

_Importance: 6 · Confidence: 1_
