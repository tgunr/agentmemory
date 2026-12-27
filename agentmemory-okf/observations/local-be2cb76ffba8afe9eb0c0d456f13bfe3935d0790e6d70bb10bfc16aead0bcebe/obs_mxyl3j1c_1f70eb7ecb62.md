---
type: CommandRun
title: Queried Hermes state DB for ln -s and mkdir command history
description: Post-tool-call hook output from terminal command execution
resource: agentmemory://observation/obs_mxyl3j1c_1f70eb7ecb62
tags: ["SQLite database query", "command history inspection", "Hermes state.db", "commandrun"]
timestamp: 2026-12-22T10:51:53.760401+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 3
confidence: 1
---
# Summary

A terminal command queried the Hermes agent state database to look for past shell commands involving symlink creation or directory creation within a specific time window. No matching records were found. The command completed successfully despite being flagged for heredoc script execution.

## Facts
- Command ran python3 against /home/davec/.hermes/state.db SQLite database
- Query searched messages table for timestamps between 1797933000 and 1797934000 containing ln -s or mkdir in content or tool_calls
- Query returned zero matching rows (empty output)
- Command exit code was 0, status ok, duration 1579ms, no error
- Command was auto-approved via a previously saved 'always' approval after being flagged for script execution via heredoc

## Concepts
- SQLite database query
- command history inspection
- Hermes state.db

## Files
- `/home/davec/.hermes/state.db`

_Importance: 3 · Confidence: 1_
