---
type: CommandRun
title: Search session lease call sites in hermes-agent
description: Ran a recursive grep across Python/TypeScript sources excluding tests
resource: agentmemory://observation/obs_mtydy01v_ba25aaa16151
tags: ["session lease", "active session", "code search", "terminal command", "commandrun"]
timestamp: 2026-09-12T12:52:49.213986+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 2
confidence: 1
---
# Summary

Investigated where session acquisition and lease refresh functions are called in the hermes-agent codebase. The matching call-site list was saved to /tmp/ku_callers.txt for follow-up analysis.

## Facts
- Command ran in ~/.hermes/hermes-agent.
- Searched for try_acquire_active_session, touch_active_session, and refresh_lease in .py, .ts, and .tsx files, excluding tests/.
- Results were written to /tmp/ku_callers.txt.
- The output file contains 10 lines.
- Command exited with code 0 and no error output.

## Concepts
- session lease
- active session
- code search
- terminal command

## Files
- `/tmp/ku_callers.txt`

_Importance: 2 · Confidence: 1_
