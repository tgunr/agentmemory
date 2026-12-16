---
type: Error
title: Terminal command failure: prohibited background wrapper
description: Attempted to use nohup/disown in foreground command
resource: agentmemory://observation/obs_mxooacd5_266a1484996b
tags: ["process management", "shell backgrounding", "terminal orchestration", "error"]
timestamp: 2026-12-15T12:23:28.793058+00:00
source: agentmemory
session_id: local-60f8938f69f1e39d2871243b5b9198f7092432048ea9b88a73d2623d33a69bbf
importance: 5
confidence: 1
---
# Summary

The agent attempted to run a long-running process (reveal-in-finder) using shell backgrounding techniques (nohup and &) within a single command string. The execution environment rejected this, requiring the agent to use the tool's built-in backgrounding capabilities for proper process tracking.

## Facts
- Command attempted: nohup reveal-in-finder --serve --port 8765 ...
- Error: Foreground command uses shell-level background wrappers (nohup/disown/setsid).
- Required fix: Use the terminal tool with background=true and notify_on_complete=true instead of shell wrappers.

## Concepts
- process management
- shell backgrounding
- terminal orchestration

## Files
- `/tmp/reveal-helper.log`
- `/tmp/reveal-helper.pid`

_Importance: 5 · Confidence: 1_
