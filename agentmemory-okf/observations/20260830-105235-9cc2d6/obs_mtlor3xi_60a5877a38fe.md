---
type: CommandRun
title: Checked for agentmemory signal tool helpers
description: tool_search and tool_describe are unavailable as shell commands
resource: agentmemory://observation/obs_mtlor3xi_60a5877a38fe
tags: ["agentmemory", "signal tools", "CLI helper unavailable", "commandrun"]
timestamp: 2026-09-03T15:34:23.139830+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 2
confidence: 1
---
# Summary

The terminal command tried to discover and inspect agentmemory signal-related tools, but both helper commands are not installed or not on PATH. No tool metadata was retrieved.

## Facts
- Command searched for agentmemory signal tools using tool_search.
- Command failed with "tool_search: command not found".
- Command attempted tool_describe for mcp__agentmemory__memory_signal_send and mcp__agentmemory__memory_signal_read.
- Command failed with "tool_describe: command not found".
- Overall shell command exited 0.

## Concepts
- agentmemory
- signal tools
- CLI helper unavailable

_Importance: 2 · Confidence: 1_
