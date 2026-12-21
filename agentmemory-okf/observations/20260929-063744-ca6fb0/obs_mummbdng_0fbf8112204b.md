---
type: Observation
title: process_manage tool schema documented
description: Tool description for polling/waiting/killing background terminal processes
resource: agentmemory://observation/obs_mummbdng_0fbf8112204b
tags: ["background process management", "terminal session handling", "stdin interaction (write/submit/close)", "subagent process handoff", "observation"]
timestamp: 2026-09-29T11:53:38.520279+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 4
confidence: 1
---
# Summary

The agent inspected the process_manage tool definition to learn how to interact with background processes. This matters because it defines the interface for long-running terminal tasks, including prompt answering, log paging, and process handoff between agents.

## Facts
- process_manage manages background terminal processes created with terminal(background=true).
- Actions: list, poll (status + new output), log (full output, paged via offset/limit), wait (block until exit or timeout, partial output on timeout), kill, write (raw stdin bytes, no newline), submit (appends Enter to answer prompts), close (EOF stdin), handoff (subagents only; transfers running process to parent).
- session_id comes from terminal background output; any unique prefix works (e.g. '4dae' for proc_4dae56ca81f6); required except for 'list'.
- Completed results remain retrievable by session_id for up to 7 days (newest 64 results per profile, rolling output tail).
- Subagent-owned processes are killed when the subagent finishes and notifications never reach the parent.

## Concepts
- background process management
- terminal session handling
- stdin interaction (write/submit/close)
- subagent process handoff

_Importance: 4 · Confidence: 1_
