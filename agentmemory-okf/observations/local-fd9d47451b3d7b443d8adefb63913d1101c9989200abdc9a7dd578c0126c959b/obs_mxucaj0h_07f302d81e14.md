---
type: CommandRun
title: Listed running agentmemory-mcp processes
description: Terminal command inspected MCP server processes on user device
resource: agentmemory://observation/obs_mxucaj0h_07f302d81e14
tags: ["process monitoring", "agentmemory-mcp", "MCP server", "Node.js processes", "commandrun"]
timestamp: 2026-12-19T11:34:19.073834+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 4
confidence: 1
---
# Summary

A process inspection command was run to find running agentmemory-mcp instances. The output shows several MCP server processes running under npm exec and direct node invocations, with clear parent-child relationships between npm wrapper processes and node child processes, all using AGENTMEMORY_FORCE_PROXY=1.

## Facts
- Multiple agentmemory-mcp processes are running, both as `npm exec @agentmemory/mcp` wrappers and direct `node /opt/homebrew/bin/agentmemory-mcp` processes
- PIDs observed range from 56225 to 57314; each npm exec process spawns a child node agentmemory-mcp process
- Environment variable AGENTMEMORY_FORCE_PROXY=1 is set on all processes; AGENTMEMORY_SECRET is also passed
- Command completed successfully with exit_code 0 and no error

## Concepts
- process monitoring
- agentmemory-mcp
- MCP server
- Node.js processes

## Files
- `/opt/homebrew/bin/agentmemory-mcp`

_Importance: 4 · Confidence: 1_
