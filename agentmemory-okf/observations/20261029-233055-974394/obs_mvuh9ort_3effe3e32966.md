---
type: file_edit
title: Update session retirement test expectations
description: Correcting assertions in test_session_profile_move.py
resource: agentmemory://observation/obs_mvuh9ort_3effe3e32966
tags: ["test assertion", "data archiving", "session management", "file_edit"]
timestamp: 2026-10-30T04:34:13.287173+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 5
confidence: 1
---
# Summary

The test was updated because archived sessions should still retain their messages when querying with include_inactive=True. This change aligns the test expectation with the actual behavior where data is archived rather than purged.

## Facts
- Modified test assertion to expect 2 messages instead of 0 when include_inactive=True
- Updated comment to clarify that retirement archives data rather than deleting it
- The test checks session state after profile adoption

## Concepts
- test assertion
- data archiving
- session management

## Files
- `/Users/davec/.hermes/hermes-agent/tests/tui_gateway/test_session_profile_move.py`

_Importance: 5 · Confidence: 1_
