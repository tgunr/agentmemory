---
type: discovery
title: process_manage tool schema for background terminal processes
description: Tool schema returned by tool_describe for process_manage
resource: agentmemory://observation/obs_mtr3a7yo_7c3856a4f496
tags: ["process_manage", "background terminal processes", "process polling, waiting, and killing", "stdin interaction", "discovery"]
timestamp: 2026-09-07T10:20:00.322634+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 4
confidence: 1
---
# Summary

The agent queried process_manage to learn how to manage background terminal processes. The schema defines polling, log paging, waiting with timeout, stdin interaction, and termination controls.

## Facts
- process_manage polls, waits on, or kills background terminal processes created with terminal(background=true).
- Actions are list, poll, log, wait, kill, write, submit, close; only action is required, session_id is required except for list.
- poll returns status and new output; log returns full output with paging via offset and limit; wait blocks until exit or timeout and returns partial output on timeout.
- submit appends Enter to answer prompts; write sends raw bytes without a newline; close sends EOF on stdin; kill terminates the process.
- session_id comes from terminal background output and any unique prefix works, e.g. '4dae' for proc_4dae56ca81f6.
- data is stdin text for write/submit; timeout is maximum seconds for wait and minimum 1; offset defaults to last 200 log lines; limit is maximum log lines and minimum 1.

## Concepts
- process_manage
- background terminal processes
- process polling, waiting, and killing
- stdin interaction

_Importance: 4 · Confidence: 1_
