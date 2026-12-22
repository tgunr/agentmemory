---
type: CommandRun
title: Terminal command failed due to None command value
description: post_tool_call hook, terminal tool
resource: agentmemory://observation/obs_mt4h52jl_cf47d26a81bf
tags: ["terminal command execution", "command validation", "file search", "Hermes database", "commandrun"]
timestamp: 2026-08-22T14:29:12.604642+00:00
source: agentmemory
session_id: 20260822_092259_0a1171
importance: 3
confidence: 1
---
# Summary

A terminal command intended to search for Hermes state database files under ~/.hermes failed to execute because the command value was None instead of a string, resulting in an immediate error with exit code -1. No files were found or accessed as a result of this failed invocation.

## Facts
- Hook: post_tool_call
- Tool: terminal
- Command attempted: find ~/.hermes -maxdepth 4 -name "state.db" 2>/dev/null; echo "---"; find ~/.hermes -maxdepth 4 -name "*.db" 2>/dev/null | head
- Error: Invalid command: expected string, got NoneType
- Exit code: -1, status: error
- Intended purpose: locate state.db and other .db files under ~/.hermes

## Concepts
- terminal command execution
- command validation
- file search
- Hermes database

## Files
- `~/.hermes/state.db`
- `~/.hermes/*.db`

_Importance: 3 · Confidence: 1_
