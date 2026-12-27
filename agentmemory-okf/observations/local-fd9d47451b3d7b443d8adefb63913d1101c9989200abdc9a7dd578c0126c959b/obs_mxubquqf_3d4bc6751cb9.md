---
type: CommandRun
title: Checked running agentmemory-mcp processes
description: Listed 8 target PIDs and counted matching node processes
resource: agentmemory://observation/obs_mxubquqf_3d4bc6751cb9
tags: ["process monitoring", "npm exec", "agentmemory-mcp", "MCP server processes", "commandrun"]
timestamp: 2026-12-19T11:19:01.143910+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 3
confidence: 1
---
# Summary

A terminal command inspected running Agent Memory MCP processes to verify their status and count. It confirmed 8 specific process PIDs are active as 'npm exec @agentmemory/mcp' and that 9 total node processes match the agentmemory-mcp pattern, indicating the MCP server fleet is running.

## Facts
- Command: ps -o pid,ppid,lstart,command -p 5061,15579,20002,50098,65667,69926,73089,94758 | cut -c1-140; echo ---; pgrep -fl 'node /opt/homebrew/bin/agentmemory-mcp' | wc -l
- Exit code: 0, status: ok, duration_ms: 370
- All 8 listed processes run 'npm exec @agentmemory/mcp'
- PPID is 2137 for 7 of 8 processes; PID 20002 has PPID 14168
- Process start dates range from Tue Dec 15 to Thu Dec 17, 2026
- pgrep count returned 9 matching 'node /opt/homebrew/bin/agentmemory-mcp' processes

## Concepts
- process monitoring
- npm exec
- agentmemory-mcp
- MCP server processes

## Files
- `/opt/homebrew/bin/agentmemory-mcp`

_Importance: 3 · Confidence: 1_
