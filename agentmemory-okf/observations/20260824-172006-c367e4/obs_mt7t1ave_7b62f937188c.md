---
type: Error
title: Process execution timeout
description: Attempted to run diskclean.sh via desktop-commander
resource: agentmemory://observation/obs_mt7t1ave_7b62f937188c
tags: ["subprocess timeout", "MCP error", "shell command execution", "error"]
timestamp: 2026-08-24T22:25:30.696568+00:00
source: agentmemory
session_id: 20260824_172006_c367e4
importance: 4
confidence: 1
---
# Summary

The attempt to run a disk cleaning script failed because the desktop-commander subprocess exited before the command could complete or the timeout was reached. This suggests the tool bridge itself crashed or timed out prematurely.

## Facts
- Command attempted: /Users/davec/bin/diskclean.sh clean --dry-run 2&>1 | head -300
- Error type: TimeoutError
- The MCP stdio subprocess for 'desktop-commander' exited unexpectedly during execution

## Concepts
- subprocess timeout
- MCP error
- shell command execution

## Files
- `/Users/davec/bin/diskclean.sh`

_Importance: 4 · Confidence: 1_
