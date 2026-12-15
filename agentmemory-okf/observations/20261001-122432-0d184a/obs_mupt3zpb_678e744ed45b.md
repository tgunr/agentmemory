---
type: discovery
title: Tool Discovery: process_manage
description: Capability description for background process management
resource: agentmemory://observation/obs_mupt3zpb_678e744ed45b
tags: ["background process management", "inter-agent handoff", "process polling", "terminal session management", "discovery"]
timestamp: 2026-10-01T17:27:09.694461+00:00
source: agentmemory
session_id: 20261001_122432_0d184a
importance: 5
confidence: 1
---
# Summary

The agent discovered the capabilities of the process_manage tool. This tool allows for advanced control over background terminal processes, including polling for output, waiting for completion, and inter-agent process handoffs.

## Facts
- Supports actions: list, poll, log, wait, kill, write, submit, close, handoff
- Background processes are identified by session_id (e.g., '4dae' for proc_4dae56ca81f6)
- Results persist for up to 7 days, up to 64 most recent results per profile
- Subagents can use 'handoff' to transfer a running process to a parent agent
- 'submit' appends a newline/Enter, while 'write' sends raw bytes

## Concepts
- background process management
- inter-agent handoff
- process polling
- terminal session management

_Importance: 5 · Confidence: 1_
