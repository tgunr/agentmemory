---
type: discovery
title: Tool Discovery: process_manage
description: Exploring terminal process management capabilities
resource: agentmemory://observation/obs_mxooayhg_793d15de1624
tags: ["process management", "subagent handoff", "terminal background processes", "stdin interaction", "discovery"]
timestamp: 2026-12-15T12:23:57.460666+00:00
source: agentmemory
session_id: local-60f8938f69f1e39d2871243b5b9198f7092432048ea9b88a73d2623d33a69bbf
importance: 3
confidence: 1
---
# Summary

The agent inspected the definition of the process_manage tool to understand how to interact with terminal processes, handle background tasks, and manage subagent process handoffs.

## Facts
- process_manage allows polling, waiting, sending input (write/submit), killing, and logging terminal processes.
- Supports background processes via session_id (retrievable up to 7 days).
- Subagents can use 'handoff' to transfer a running process to a parent agent.
- Difference between 'write' (raw bytes) and 'submit' (appends newline) is defined.

## Concepts
- process management
- subagent handoff
- terminal background processes
- stdin interaction

_Importance: 3 · Confidence: 1_
