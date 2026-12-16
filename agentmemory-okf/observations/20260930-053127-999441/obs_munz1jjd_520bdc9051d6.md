---
type: discovery
title: Tool Discovery: process_manage
description: Detailed documentation for background process management
resource: agentmemory://observation/obs_munz1jjd_520bdc9051d6
tags: ["background process management", "terminal process control", "subagent process handoff", "asynchronous process polling", "discovery"]
timestamp: 2026-09-30T10:37:40.775901+00:00
source: agentmemory
session_id: 20260930_053127_999441
importance: 5
confidence: 1
---
# Summary

The agent retrieved the technical specification for the process_manage tool. This tool is essential for interacting with long-running background tasks, handling terminal input, and managing subagent process lifecycle.

## Facts
- The tool manages background terminal processes via session_id.
- Supported actions: list, poll, log, wait, kill, write, submit, close, handoff.
- 'submit' appends a newline (simulates Enter), while 'write' sends raw bytes.
- 'handoff' allows subagents to transfer running processes to parent agents.
- Results are retrievable for up to 7 days, with a limit of 64 results per profile.

## Concepts
- background process management
- terminal process control
- subagent process handoff
- asynchronous process polling

_Importance: 5 · Confidence: 1_
