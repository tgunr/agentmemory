---
type: file_edit
title: Add bang-mode client gating to prompt handlers
description: methods_prompt.py patch uses os.getenv without importing os
resource: agentmemory://observation/obs_muokh7ug_5ee4d5babb83
tags: ["Python module import", "JSON-RPC handlers", "bang mode gating", "undefined variable error", "file_edit"]
timestamp: 2026-09-30T20:37:44.054017+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

A patch added bang-mode command gating for desktop/dashboard clients to methods_prompt.py, referencing os.getenv without importing the os module. The edit applied successfully but Pyright reports an undefined variable error at line 15, so the missing import must be added before the code can run.

## Facts
- Patched /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py
- Added _BANG_DISALLOWED_CLIENTS frozenset reading HERMES_BANG_DISALLOWED_CLIENTS env var via os.getenv
- Added _bang_allowed_for_client(params) function checking client/source against disallowed set
- Pyright error [15:17]: "os" is not defined (reportUndefinedVariable) — missing import os
- Lint status ok, but LSP diagnostics introduce an error

## Concepts
- Python module import
- JSON-RPC handlers
- bang mode gating
- undefined variable error

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 5 · Confidence: 1_
