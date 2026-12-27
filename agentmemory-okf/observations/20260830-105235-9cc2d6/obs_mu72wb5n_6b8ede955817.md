---
type: FileRead
title: Read methods_tools.py JSON-RPC handlers from stale worktree
description: ~/.hermes/hermes-agent/.kilo/worktrees/foil-mailman/tui_gateway/methods_tools.py
resource: agentmemory://observation/obs_mu72wb5n_6b8ede955817
tags: ["JSON-RPC handlers", "shell argument substitution ($1/$@)", "stale worktree reference implementation", "method registry", "fileread"]
timestamp: 2026-09-18T14:53:30.103932+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 3
confidence: 1
---
# Summary

Read the first 60 lines of methods_tools.py from a stale worktree helper reference implementation in ~/.hermes/hermes-agent. The file contains JSON-RPC tool handlers moved verbatim from server.py, including the system.battery handler and quick command argument substitution logic ($1/$@ with shlex.quote), demonstrating how handlers are rebound onto server.py globals at install time.

## Facts
- File path: ~/.hermes/hermes-agent/.kilo/worktrees/foil-mailman/tui_gateway/methods_tools.py
- Contains JSON-RPC handlers for system/slash.exec/insights/rollback/browser-plugins-cron-skills moved verbatim from server.py
- Handler bodies are byte-identical to pre-split server.py form, rebound onto server.py globals at install time via method_ctx.py
- Defines _substitute_quick_command_args for shell $1/$@ argument substitution using shlex.quote
- Implements system.battery handler using agent.battery.read_battery returning available/percent/plugged/category
- File resides in a stale worktree serving as a reference implementation

## Concepts
- JSON-RPC handlers
- shell argument substitution ($1/$@)
- stale worktree reference implementation
- method registry

## Files
- `~/.hermes/hermes-agent/.kilo/worktrees/foil-mailman/tui_gateway/methods_tools.py`

_Importance: 3 · Confidence: 1_
