---
type: FileRead
title: Read methods_tools.py (lines 490-529)
description: Inspecting command dispatch logic
resource: agentmemory://observation/obs_mtf7spoj_d769bc3c3897
tags: ["subprocess execution", "environment sanitization", "command dispatch pattern", "Windows encoding compatibility", "fileread"]
timestamp: 2026-08-30T02:53:07.455719+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 5
confidence: 1
---
# Summary

The user is inspecting the implementation of the command dispatch method in the TUI gateway. The code includes critical security sanitization for subprocess environments and specific error handling for Windows encoding compatibility.

## Facts
- The `@method("command.dispatch")` handler manages command resolution and execution.
- Quick commands of type "exec" run within the TUI server process.
- Environment variables are sanitized via `build_subprocess_env()` to prevent credential leakage from `os.environ`.
- The code uses an absolute import for `_substitute_quick_command_args` to avoid a `NameError` caused by scope issues during handler rebinding.
- Subprocess execution uses `encoding="utf-8"` and `errors="replace"` to prevent crashes from locale mismatches on Windows (#53137).

## Concepts
- subprocess execution
- environment sanitization
- command dispatch pattern
- Windows encoding compatibility

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
