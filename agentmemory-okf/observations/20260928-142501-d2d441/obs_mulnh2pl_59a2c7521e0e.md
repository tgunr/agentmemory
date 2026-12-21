---
type: discovery
title: process_manage tool schema for background terminal processes
description: Tool description retrieved via tool_describe for process_manage
resource: agentmemory://observation/obs_mulnh2pl_59a2c7521e0e
tags: ["background process management", "terminal process lifecycle", "stdin interaction", "subagent process handoff", "tool schema discovery", "discovery"]
timestamp: 2026-09-28T19:38:17.711652+00:00
source: agentmemory
session_id: 20260928_142501_d2d441
importance: 4
confidence: 1
---
# Summary

The agent looked up the process_manage tool schema to understand how to manage background terminal processes. The tool provides lifecycle control (poll, wait, log, kill) and stdin interaction (write, submit, close), plus a subagent handoff mechanism. This matters for long-running or interactive background commands and for orchestrating child-agent processes.

## Facts
- process_manage polls, waits on, or kills background terminal processes started with terminal(background=true).
- Completed results remain retrievable by session_id when resuming their owning conversation for up to 7 days, newest 64 results per profile, with a rolling output tail.
- Actions: list, poll, log, wait, kill, write, submit, close, handoff.
- poll returns status plus new output; log returns full output paged via offset (default last 200 lines) and limit; wait blocks until exit or timeout and returns partial output on timeout.
- write sends raw bytes with no newline; submit appends Enter to answer prompts; close sends EOF to stdin; kill terminates the process.
- handoff is subagent-only and transfers a running process to the parent agent, which then receives its completion; the data field is one sentence describing the process purpose.
- Subagent-owned processes are killed when the subagent finishes and their notifications never reach the parent.
- session_id comes from terminal background output and any unique prefix works; session_id is required except for list. timeout has a minimum of 1 second.

## Concepts
- background process management
- terminal process lifecycle
- stdin interaction
- subagent process handoff
- tool schema discovery

_Importance: 4 · Confidence: 1_
