---
type: CommandRun
title: Inspected npm exec @agentmemory/mcp process tree
description: Ran ps via terminal tool on user device to check MCP server processes and their parent
resource: agentmemory://observation/obs_mxuc8lz6_3baf9b575109
tags: ["process inspection", "MCP server", "npm exec", "Zed editor", "commandrun"]
timestamp: 2026-12-19T11:32:49.602590+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the process tree for two npm exec @agentmemory/mcp processes, revealing they are child processes of the Zed editor (PID 2137). This confirms the MCP server is running under Zed on the user's device. The command completed successfully with exit code 0.

## Facts
- Tool: terminal, command ran ps to inspect PIDs 56225 and 56340 plus their parent
- Both PIDs 56225 and 56340 are "npm exec @agentmemory/mcp" processes started Sat Dec 19 05:32:10 2026
- Parent process (PPID 2137) is /Applications/Zed.app/Contents/MacOS/zed
- Command exit code: 0, duration: 241ms, no error
- Tool call ID: call_c919f615c300e9618757fd4d

## Concepts
- process inspection
- MCP server
- npm exec
- Zed editor

## Files
- `/Applications/Zed.app/Contents/MacOS/zed`

_Importance: 4 · Confidence: 1_
