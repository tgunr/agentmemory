---
type: CommandRun
title: Process inspection reveals multiple agentmemory-mcp instances
description: Post-tool hook output from terminal command on user device
resource: agentmemory://observation/obs_mxubwbab_48834fa23289
tags: ["agentmemory-mcp", "process management", "MCP server instances", "npm exec", "commandrun"]
timestamp: 2026-12-19T11:23:15.875680+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to inspect the process tree and running agentmemory-mcp instances. The output confirms Zed.app and its kilo external agent are active, with multiple npm exec @agentmemory/mcp wrapper processes and corresponding node agentmemory-mcp worker processes running in parallel, indicating several MCP server instances are operational.

## Facts
- Command checked PIDs 2137 and 14168 (Zed app and kilo acp agent) plus a list of candidate process PIDs
- Zed.app (PID 2137, PPID 1) and kilo acp (PID 14168, PPID 2137) are running
- Seven npm exec @agentmemory/mcp processes have PPID 2137 (spawned by Zed)
- Process 20002 (npm exec @agentmemory/mcp) has PPID 14168 (spawned by kilo acp)
- pgrep shows alternating npm exec @agentmemory/mcp wrapper processes and node /opt/homebrew/bin/agentmemory-mcp worker processes
- Command completed with exit_code 0 and no error

## Concepts
- agentmemory-mcp
- process management
- MCP server instances
- npm exec

## Files
- `/opt/homebrew/bin/agentmemory-mcp`
- `/Applications/Zed.app/Contents/MacOS/zed`
- `/Users/davec/Library/Application Support/Zed/external_agents/registry/kilo/v_7.8.32_adf08b798dddc179_64036e4ff5245d50/kilo`

_Importance: 4 · Confidence: 1_
