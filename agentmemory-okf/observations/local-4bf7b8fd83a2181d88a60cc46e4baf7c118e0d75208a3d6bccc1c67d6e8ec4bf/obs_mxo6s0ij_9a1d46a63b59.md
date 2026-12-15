---
type: discovery
title: Tool Discovery: process_manage
description: Detailed documentation for process management tool
resource: agentmemory://observation/obs_mxo6s0ij_9a1d46a63b59
tags: ["process management", "subagent handoff", "stdin interaction", "background processes", "discovery"]
timestamp: 2026-12-15T04:13:20.155659+00:00
source: agentmemory
session_id: local-4bf7b8fd83a2181d88a60cc46e4baf7c118e0d75208a3d6bccc1c67d6e8ec4bf
importance: 3
confidence: 1
---
# Summary

The agent inspected the definition of the 'process_manage' tool to understand how to interact with background processes. This includes managing process lifecycles, reading logs, and communicating with running applications via stdin.

## Facts
- Tool 'process_manage' allows polling, waiting, sending input, or killing terminal processes.
- Supports 'submit' (appends Enter) vs 'write' (raw bytes) for stdin interaction.
- Subagents can use 'handoff' to transfer running processes to parent agents.
- Results are retrievable via session_id for up to 7 days (max 64 results).
- Actions include: list, poll, log, wait, kill, write, submit, close, handoff.

## Concepts
- process management
- subagent handoff
- stdin interaction
- background processes

_Importance: 3 · Confidence: 1_
