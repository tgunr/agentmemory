---
type: file_edit
title: Rename exit_code to bang_exit in prompt streaming response
description: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py line 617
resource: agentmemory://observation/obs_muokn47h_0d2198b6393f
tags: ["Python dictionary key rename", "API response field rename", "Pyright undefined variable", "streaming command response", "file_edit"]
timestamp: 2026-09-30T20:42:19.274188+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

A patch renamed the JSON response key from "exit_code" to "bang_exit" when returning a streaming result for a bang command in methods_prompt.py. The edit succeeded and lint passed, though Pyright flags an undefined variable _ok on the same line, which may be pre-existing or unrelated to this change.

## Facts
- Changed response dictionary key from "exit_code" to "bang_exit" in the _ok return value
- Edit applied successfully with lint status ok
- Pyright LSP reports "_ok" is not defined [reportUndefinedVariable] at line 617
- Change occurs after _emit("message.complete", ...) in a streaming bang command handler

## Concepts
- Python dictionary key rename
- API response field rename
- Pyright undefined variable
- streaming command response

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 4 · Confidence: 1_
