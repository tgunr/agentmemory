---
type: Error
title: Terminal command rejected due to backgrounding syntax
description: post_tool_call hook for terminal tool
resource: agentmemory://observation/obs_mt4eomh8_2e8f2d30af77
tags: ["terminal command execution", "background process management", "MCP server startup verification", "error"]
timestamp: 2026-08-22T13:20:26.057586+00:00
source: agentmemory
session_id: 20260822_074946_306990
importance: 3
confidence: 1
---
# Summary

A terminal command was run to verify that basic-memory can load its config and start its MCP server. The command failed immediately because it used shell backgrounding (&) which the terminal tool does not permit in foreground mode. The system returned an error directing the caller to use background=true with notify_on_complete=true for bounded background jobs instead.

## Facts
- Command attempted to verify basic-memory via status, doctor, and mcp subcommands
- Basic-memory binary located at /Users/davec/.local/bin/basic-memory
- Command used shell backgrounding (&) which is not allowed in foreground terminal mode
- Error message instructs to use background=true parameter and notify_on_complete=true instead
- Exit code was -1, status was error, no stdout output produced

## Concepts
- terminal command execution
- background process management
- MCP server startup verification

## Files
- `/Users/davec/.local/bin/basic-memory`

_Importance: 3 · Confidence: 1_
