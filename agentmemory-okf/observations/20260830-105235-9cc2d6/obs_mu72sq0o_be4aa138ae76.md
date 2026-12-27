---
type: FileRead
title: command.dispatch and slash.exec command routing in methods_tools.py
description: Read lines 834-898 of tui_gateway/methods_tools.py
resource: agentmemory://observation/obs_mu72sq0o_be4aa138ae76
tags: ["command routing", "slash command execution", "session home scope", "slash worker spawn locking", "issue #110695", "fileread"]
timestamp: 2026-09-18T14:50:42.739994+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

The file read revealed the command dispatch and slash execution logic in the TUI gateway. command.dispatch routes commands through load-bearing ordered stages inside a session home scope, addressing issue #110695 where secondary-only skills must resolve against the same profile. slash.exec manages live slash output, blocks snapshot restores from mutating live state, routes pending-input commands to command.dispatch, and lazily spawns a slash worker with locking to avoid concurrent worker duplication leaks.

## Facts
- command.dispatch (line 834) resolves commands through ordered stages: quick > plugin > bundle > skill > built-in within _session_home_scope
- slash.exec (line 854) handles slash command execution with live output capture, worker-blocked commands, pending-input routing, and plugin fallback
- Issue #110695 requires secondary-only skills and bundles to resolve under the same profile via _session_home_scope
- Slash worker first-use spawn is serialized with _slash_spawn_lock to prevent duplicate worker leaks from concurrent RPC calls
- Session control snapshots are published after successful session control slash commands without errors

## Concepts
- command routing
- slash command execution
- session home scope
- slash worker spawn locking
- issue #110695

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
