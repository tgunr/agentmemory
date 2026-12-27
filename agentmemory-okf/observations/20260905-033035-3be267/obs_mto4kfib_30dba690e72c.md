---
type: FileRead
title: Read methods_tools.py showing active merge conflict
description: Lines 1-50 of 2152; HEAD side defines _substitute_quick_command_args, incoming side starts shared helpers block
resource: agentmemory://observation/obs_mto4kfib_30dba690e72c
tags: ["Git merge conflict resolution", "Python handler registry", "Shell argument substitution ($1, $@)", "TUI gateway methods", "fileread"]
timestamp: 2026-09-05T08:32:37.750520+00:00
source: agentmemory
session_id: 20260905_033035_3be267
importance: 5
confidence: 1
---
# Summary

Read the first 50 lines of methods_tools.py, which exposes JSON-RPC handlers for tools, system, slash commands, insights, rollback, plugins, cron, skills, and MCP. The file currently contains an unresolved merge conflict: the HEAD branch defines _substitute_quick_command_args for replacing $1/$@ in command configs with shell-quoted arguments, while the incoming branch begins a "Shared helpers" section. This conflict needs resolution before the module can be used cleanly.

## Facts
- Path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- File size: 101523 bytes, 2152 total lines, content truncated after line 50
- Git merge conflict marker present between lines 17 and 49 (<<<<< HEAD / =======)
- HEAD side defines _substitute_quick_command_args(cmd, arg) for $1/$@ shell-quoted argument substitution
- Incoming side begins with "# ─── Shared helpers ──────────────────────────────────────────────────────────"
- Module uses HandlerRegistry/bind_module from .method_ctx and rebinds onto server.py globals at install time
- Helper naming convention requires _cmd_/ _toolset_/ _mcp_ prefixes to avoid colliding with server.py globals

## Concepts
- Git merge conflict resolution
- Python handler registry
- Shell argument substitution ($1, $@)
- TUI gateway methods

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
