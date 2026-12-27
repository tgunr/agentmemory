---
type: file_edit
title: Rename exit_code assertion to bang_exit in bang gateway test
description: /Users/davec/.hermes/hermes-agent/tests/tui_gateway/test_bang_gateway.py
resource: agentmemory://observation/obs_muoknjse_629307d23ac0
tags: ["test assertion", "field rename", "bang command", "comando bang", "file_edit"]
timestamp: 2026-09-30T20:42:39.467748+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

A test assertion in the bang gateway test was updated to check for the bang_exit field instead of exit_code, reflecting a rename of the command exit status field in the response payload. The edit was applied cleanly and passed linting.

## Facts
- Changed assertion from resp["result"].get("exit_code") == 0 to resp["result"].get("bang_exit") == 0
- Change applied at line 38 of test_bang_gateway.py
- Patch succeeded with lint status ok

## Concepts
- test assertion
- field rename
- bang command
- comando bang

## Files
- `/Users/davec/.hermes/hermes-agent/tests/tui_gateway/test_bang_gateway.py`

_Importance: 5 · Confidence: 1_
