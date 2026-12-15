---
type: file_write
title: Create session profile move tests
description: Adding pytest suite for session.profile.move functionality
resource: agentmemory://observation/obs_mvuh91yu_f9ef3511db4f
tags: ["session migration", "data archiving", "profile management", "pytest fixtures", "state.db", "file_write"]
timestamp: 2026-10-30T04:33:43.731139+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 5
confidence: 1
---
# Summary

A new test file was created to verify the implementation of the session.profile.move method. This ensures data integrity during profile transfers by checking compression lineage preservation and archival logic.

## Facts
- Test covers moving sessions between different profile state.db files.
- Validates that source rows are archived (end_reason='adopted_by_profile', archived=1) rather than deleted.
- Verifies error handling for: session already in target profile, move to same profile, unknown sessions, and moving active/running sessions.
- Requires hermes_state.SessionDB for database state verification.

## Concepts
- session migration
- data archiving
- profile management
- pytest fixtures
- state.db

## Files
- `/Users/davec/.hermes/hermes-agent/tests/tui_gateway/test_session_profile_move.py`

_Importance: 5 · Confidence: 1_
