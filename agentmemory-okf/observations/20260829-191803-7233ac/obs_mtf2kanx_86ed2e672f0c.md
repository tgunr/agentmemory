---
type: FileRead
title: Read tui_gateway/methods_tools.py (Tools & JSON-RPC handlers)
description: TUI gateway handler module, byte-identical split from server.py
resource: agentmemory://observation/obs_mtf2kanx_86ed2e672f0c
tags: ["JSON-RPC handlers", "TUI gateway", "shell quoting", "method registry", "fileread"]
timestamp: 2026-08-30T00:26:36.666692+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 3
confidence: 1
---
# Summary

The file is the TUI gateway's consolidated JSON-RPC handler module for tools, system, slash.exec, insights, rollback, browser, plugins, cron, and skills. It was split verbatim from server.py and rebinds onto server.py globals at install time via method_ctx. Only the header and the arg-substitution helper were visible in this truncated read.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py (2637 lines, 102364 bytes)
- Handlers registered via HandlerRegistry and @method decorator (e.g. system.battery)
- Defines _substitute_quick_command_args for shell-quoted $1/$@ arg substitution in quick commands
- Profile-scoped helpers available via _profile_scoped
- Read was truncated at 40 lines; full content not yet inspected

## Concepts
- JSON-RPC handlers
- TUI gateway
- shell quoting
- method registry

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 3 · Confidence: 1_
