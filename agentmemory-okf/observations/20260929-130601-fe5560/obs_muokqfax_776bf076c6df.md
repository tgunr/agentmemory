---
type: file_edit
title: Add message.start emission before line append helper
description: methods_prompt.py edit inserts _emit call at line 600
resource: agentmemory://observation/obs_muokqfax_776bf076c6df
tags: ["Python file edit", "undefined variable", "Pyright diagnostics", "tui_gateway", "file_edit"]
timestamp: 2026-09-30T20:44:53.623539+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

A patch inserted a `_emit("message.start", sid)` call plus a blank line into methods_prompt.py before the `_append_line` helper. The file edit succeeded, but LSP diagnostics flag `_emit` as undefined at the new call site, indicating a missing import or scope issue that needs resolution before the change is sound.

## Facts
- Path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py
- Inserted `_emit("message.start", sid)` and blank line after `cwd = _session_cwd(session)`
- Edit succeeded, but Pyright reports ERROR at 603:5: "_emit" is not defined [reportUndefinedVariable]

## Concepts
- Python file edit
- undefined variable
- Pyright diagnostics
- tui_gateway

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 5 · Confidence: 1_
