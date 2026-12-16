---
type: discovery
title: Tool Discovery: process_manage
description: Inspection of process management capabilities
resource: agentmemory://observation/obs_mxosbggb_93af0e548017
tags: ["process management", "subagent handoff", "background processes", "terminal interaction", "discovery"]
timestamp: 2026-12-15T14:16:19.211715+00:00
source: agentmemory
session_id: local-8eb731d20960134b861630891c444dd2217b4389f92180352473176166d71a69
importance: 4
confidence: 1
---
# Summary

The agent queried the description for the 'process_manage' tool. This reveals how to interact with long-running background terminal processes and manage subagent process handoffs.

## Facts
- process_manage allows polling, waiting, sending input, or killing terminal processes.
- Supports background processes with session_id tracking for up to 7 days.
- Actions include: list, poll, log, wait, kill, write, submit, close, and handoff.
- handoff action allows subagents to transfer running processes to parent agents.
- submit appends a newline (Enter), while write sends raw bytes.

## Concepts
- process management
- subagent handoff
- background processes
- terminal interaction

_Importance: 4 · Confidence: 1_
