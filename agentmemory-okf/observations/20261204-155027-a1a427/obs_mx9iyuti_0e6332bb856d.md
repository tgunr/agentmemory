---
type: discovery
title: Described process_manage terminal process control tool
description: tool_describe returned the full interface and parameters for process_manage
resource: agentmemory://observation/obs_mx9iyuti_0e6332bb856d
tags: ["process_manage", "terminal process control", "subprocess management", "tool_describe", "discovery"]
timestamp: 2026-12-04T21:58:02.118580+00:00
source: agentmemory
session_id: 20261204_155027_a1a427
importance: 3
confidence: 1
---
# Summary

The agent called tool_describe to inspect the process_manage tool, receiving its full parameter schema and behavioral description. This reveals how background terminal processes can be polled, waited on, killed, and handed off between agents, with results cached per session for up to seven days.

## Facts
- process_manage supports actions: list, poll, log, wait, kill, write, submit, close, handoff
- session_id is required for all actions except list; any unique prefix of the background process ID works
- poll returns status plus new output; log returns full paged output; wait blocks until exit or timeout with partial output on timeout
- write sends raw stdin bytes without newline; submit appends Enter to answer prompts; close sends EOF to stdin; kill terminates the process
- handoff transfers a running subagent-owned process to the parent agent with a one-sentence purpose description
- Completed results remain retrievable by session_id for up to 7 days, newest 64 results per profile, with rolling output tail
- tool_describe call completed in 569 ms with status ok and no error

## Concepts
- process_manage
- terminal process control
- subprocess management
- tool_describe

_Importance: 3 · Confidence: 1_
