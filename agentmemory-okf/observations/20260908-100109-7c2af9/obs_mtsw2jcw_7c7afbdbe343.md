---
type: Error
title: Python execution failure: skills_list not found
description: Attempted to verify AgentMemory installation via subprocess
resource: agentmemory://observation/obs_mtsw2jcw_7c7afbdbe343
tags: ["subprocess error", "MCP skills", "AgentMemory", "CLI tool discovery", "error"]
timestamp: 2026-09-08T16:33:36.893524+00:00
source: agentmemory
session_id: 20260908_100109_7c2af9
importance: 4
confidence: 1
---
# Summary

The agent attempted to run a diagnostic script to check for the presence of the AgentMemory skill using the 'skills_list' CLI tool. The execution failed because 'skills_list' is not in the system PATH or is not installed in the current environment.

## Facts
- The command 'skills_list' failed with FileNotFoundError [Errno 2]
- The script was attempting to list MCP category skills to find 'AgentMemory'
- Execution environment uses Python 3.13.2

## Concepts
- subprocess error
- MCP skills
- AgentMemory
- CLI tool discovery

_Importance: 4 · Confidence: 1_
