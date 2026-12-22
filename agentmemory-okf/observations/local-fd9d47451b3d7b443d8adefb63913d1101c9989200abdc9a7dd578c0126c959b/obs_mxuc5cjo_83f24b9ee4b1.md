---
type: CommandRun
title: Cleanup and inspect agentmemory processes after port kill
description: post_tool_call hook, terminal command on user device
resource: agentmemory://observation/obs_mxuc5cjo_83f24b9ee4b1
tags: ["process cleanup", "orphaned MCP server processes", "agentmemory", "ポート クリーンアップ", "commandrun"]
timestamp: 2026-12-19T11:30:17.412496+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

Ran a cleanup command to kill stale processes and verify ports 3111/3113 are free, then listed remaining agentmemory processes. Despite killing two PIDs, many agentmemory MCP server processes (npm exec and node variants) are still alive, suggesting orphaned or respawned instances that may need further cleanup.

## Facts
- Command killed PIDs 62674 and 63273, slept 4s, then checked TCP listeners on ports 3111 and 3113
- No listeners found on ports 3111 or 3113 (lsof returned empty)
- pgrep for 'iii --config|MCP_Local/agentmemory.*index.mjs|dist/index.mjs' returned no matches
- 18 remaining agentmemory-ish processes still running across npm exec @agentmemory/mcp, node /opt/homebrew/bin/agentmemory-mcp, and node /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs
- Command completed successfully with exit_code 0, duration 5005ms, no error

## Concepts
- process cleanup
- orphaned MCP server processes
- agentmemory
- ポート クリーンアップ

## Files
- `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`
- `/opt/homebrew/bin/agentmemory-mcp`

_Importance: 5 · Confidence: 1_
