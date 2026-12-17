---
type: CommandRun
title: pytest failure in session profile move test
description: Running tests for tui_gateway session migration
resource: agentmemory://observation/obs_mvuh9kor_6fa6416a67ef
tags: ["session migration", "SQLite WAL mode", "pytest failure", "data archiving", "commandrun"]
timestamp: 2026-10-30T04:34:07.992582+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 6
confidence: 1
---
# Summary

The test for moving a session between profiles failed because messages were still being returned from the source database after the move, even though the session was intended to be retired/archived. The expected outcome was an empty message list for the source session, but the messages still exist in the database.

## Facts
- Test 'test_moves_session_and_archives_the_source' failed in tests/tui_gateway/test_session_profile_move.py
- AssertionError: expected empty list for messages in source profile after move, but found 2 items
- The source session is correctly marked as archived and end_reason is 'adopted_by_profile'
- SQLite WAL-reset corruption bug warning detected; system using journal_mode=DELETE

## Concepts
- session migration
- SQLite WAL mode
- pytest failure
- data archiving

## Files
- `tests/tui_gateway/test_session_profile_move.py`

_Importance: 6 · Confidence: 1_
