---
type: CommandRun
title: Hermes MCP desktop-commander test command failed
description: read_terminal hook attempted `hermes mcp test desktop-commander 2>&1` with 30s timeout
resource: agentmemory://observation/obs_mt7h5ykm_5359a3d335cd
tags: ["MCP server testing", "Hermes CLI", "terminal command execution", "post_tool_call hook", "commandrun"]
timestamp: 2026-08-24T16:53:12.642489+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 4
confidence: 1
---
# Summary

The read_terminal tool ran the Hermes MCP test command for desktop-commander during a post_tool_call hook, but the operation failed because no in-app terminal was available or the read timed out after 30 seconds. This indicates the terminal environment was not initialized or responsive when the command was invoked.

## Facts
- Command: hermes mcp test desktop-commander 2>&1
- Timeout: 30 seconds
- Error: No in-app terminal is open, or the read timed out.
- Hook: post_tool_call
- Timestamp: 2026-08-24T16:53:12.642489+00:00

## Concepts
- MCP server testing
- Hermes CLI
- terminal command execution
- post_tool_call hook

_Importance: 4 · Confidence: 1_
