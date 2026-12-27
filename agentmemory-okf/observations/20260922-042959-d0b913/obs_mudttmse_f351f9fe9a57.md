---
type: discovery
title: process_manage tool specification discovered
description: Describes polling, waiting, killing, and controlling background terminal processes
resource: agentmemory://observation/obs_mudttmse_f351f9fe9a57
tags: ["background process management", "terminal process control", "subprocess handoff", "discovery"]
timestamp: 2026-09-23T08:13:51.899747+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

The process_manage tool was described, revealing its full API for controlling background terminal processes. It supports lifecycle actions (poll, wait, kill, close), I/O actions (write, submit), log retrieval, and subagent process handoff. Results persist up to 7 days with a rolling window of the newest 64 per profile.

## Facts
- Tool: process_manage — manages background terminal processes started with terminal(background=true)
- Supported actions: list, poll, log, wait, kill, write, submit, close, handoff
- session_id (unique prefix, e.g., '4dae') is required for all actions except 'list'
- write sends raw stdin bytes without newline; submit appends Enter to answer prompts
- close sends EOF to stdin; kill terminates the process
- wait blocks until exit or timeout, returning partial output on timeout
- poll returns status + new output; log returns full paged output with offset/limit
- Completed results remain retrievable by session_id for up to 7 days (newest 64 per profile)
- handoff (subagents only) transfers a running process to the parent agent with a one-sentence purpose
- Subagent-owned processes are killed when the subagent finishes; their notifications never reach the parent

## Concepts
- background process management
- terminal process control
- subprocess handoff

_Importance: 4 · Confidence: 1_
