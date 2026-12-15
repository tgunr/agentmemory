---
type: discovery
title: Tool Description: process_manage
description: Inspecting capabilities of the process management tool
resource: agentmemory://observation/obs_mxohubmc_7ce2b864b798
tags: ["process management", "subagent handoff", "background processes", "terminal interaction", "discovery"]
timestamp: 2026-12-15T09:23:03.636526+00:00
source: agentmemory
session_id: local-53ba8f631e7993a6608042dbaaf54b81784c0ef897ae9637ba3f66aabf20116f
importance: 3
confidence: 1
---
# Summary

The agent queried the description for the 'process_manage' tool to understand how to interact with terminal processes, manage background tasks, and handle subagent process handoffs.

## Facts
- process_manage allows polling, waiting, sending input, or killing terminal processes.
- Supports background processes via session_id, retrievable for up to 7 days.
- Actions include: list, poll, log, wait, kill, write, submit, close, and handoff.
- submit appends a newline (Enter), while write sends raw bytes.
- handoff allows subagents to transfer running processes to parent agents.

## Concepts
- process management
- subagent handoff
- background processes
- terminal interaction

_Importance: 3 · Confidence: 1_
