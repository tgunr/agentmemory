---
type: file_edit
title: Rename exit_code to bang_exit in test assertion
description: Patch updated test_bang_gateway.py assertion key
resource: agentmemory://observation/obs_muoknp05_416ab849ea75
tags: ["test assertion", "patch edit", "file_edit"]
timestamp: 2026-09-30T20:42:46.227472+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

A patch modified the assertion in test_bang_gateway.py, changing resp["result"]["exit_code"] == 1 to resp["result"]["bang_exit"] == 1. The edit succeeded and lint validation passed, indicating the test now checks the bang_exit field instead of exit_code.

## Facts
- Changed assertion key from exit_code to bang_exit in test_bang_gateway.py
- Patch applied successfully to /Users/davec/.hermes/hermes-agent/tests/tui_gateway/test_bang_gateway.py
- Lint check passed with status ok

## Concepts
- test assertion
- patch edit

## Files
- `/Users/davec/.hermes/hermes-agent/tests/tui_gateway/test_bang_gateway.py`

_Importance: 4 · Confidence: 1_
