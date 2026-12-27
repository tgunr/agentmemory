---
type: FileRead
title: Regression test for desktop turn rows splitting across sessions
description: tests/tui_gateway/test_submit_row_session_target.py
resource: agentmemory://observation/obs_muok8xsn_2e097595acf0
tags: ["session targeting", "compression continuation", "OFF-turn write", "desktop turn", "regression test", "fileread"]
timestamp: 2026-09-30T20:31:17.781664+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 7
confidence: 1
---
# Summary

Read the first 80 lines of the regression test documenting a session-targeting bug where a single Desktop turn's rows split across parent and child sessions after agent session rotation. The test exercises the real compression-continuation rotation path and checks that rows remain in one session.

## Facts
- Test file: tests/tui_gateway/test_submit_row_session_target.py
- Issue #123545: one Desktop turn writes its user row and tool rows into TWO sessions
- prompt.submit's durable user row is an OFF-turn write carrying only session["session_key"], because the agent may not be built yet
- The turn's transcript is flushed under agent.session_id, which diverges from session_key during compression continuation, lease-wait re-resolve, or adopted tip
- Result: user row lands in parent session, every tool row and final assistant text land in child session
- Regression test drives real rotation via publish_compression_child (closes parent, mints continuation) and asserts one turn's rows stay in ONE session
- reopen_parent models session.resume reopening the parent row; left closed, the _ended_by_compression guard refuses the submit append
- Helpers defined: _flush_agent, _desktop_session, _rotate_to_compression_child, _rows, _rotated_session

## Concepts
- session targeting
- compression continuation
- OFF-turn write
- desktop turn
- regression test

## Files
- `tests/tui_gateway/test_submit_row_session_target.py`

_Importance: 7 · Confidence: 1_
