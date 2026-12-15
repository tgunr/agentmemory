---
type: discovery
title: Tool Discovery: process_manage
description: Detailed capability inspection of process management tool
resource: agentmemory://observation/obs_mxomsnlo_c095f65e8fff
tags: ["process management", "background processes", "subagent handoff", "stdin interaction", "discovery"]
timestamp: 2026-12-15T11:41:43.932681+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 5
confidence: 1
---
# Summary

The agent inspected the 'process_manage' tool to understand how to interact with terminal processes. This enables managing background tasks, interacting with CLI prompts, and handling subagent process handoffs.

## Facts
- process_manage allows polling, waiting, sending input, or killing terminal processes.
- Supports background processes with session_id retrieval for up to 7 days.
- Distinguishes between 'write' (raw bytes) and 'submit' (appends Enter).
- Includes 'handoff' capability for subagents to transfer running processes to parent agents.
- Provides 'poll' for status/new output and 'log' for full paged output.

## Concepts
- process management
- background processes
- subagent handoff
- stdin interaction

_Importance: 5 · Confidence: 1_
