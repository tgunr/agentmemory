---
type: discovery
title: process_manage tool description for background terminal processes
description: Tool schema retrieved via tool_describe for managing background terminal processes
resource: agentmemory://observation/obs_mwjcjbv9_f3d92b0d098e
tags: ["process_manage", "background terminal processes", "stdin handling", "subagent handoff", "process polling and logging", "discovery"]
timestamp: 2026-11-16T14:15:59.401180+00:00
source: agentmemory
session_id: local-d8990a682912bc769e4607cb9d9345167e788d3b6f7b6fe407e0640a823d637a
importance: 4
confidence: 1
---
# Summary

The agent retrieved the schema for process_manage, the tool used to control background terminal processes. The details define how to poll, read logs, block on completion, send stdin, and hand off long-running processes across agent boundaries. This matters for orchestrating background commands reliably and avoiding lost process results or notifications.

## Facts
- process_manage polls, waits on, sends input to, or kills terminal(background=true) processes; completed results remain retrievable by session_id when resuming the owning conversation for up to 7 days (newest 64 results per profile, rolling output tail).
- Actions: list, poll, log, wait, kill, write, submit, close, handoff. poll returns status plus new output; log returns full output paged (offset, default last 200, limit max lines); wait blocks until exit or timeout and returns partial output on timeout; write sends raw stdin bytes with no newline; submit appends Enter to answer prompts; close sends EOF to stdin; kill terminates.
- Parameters: action (required), session_id (required except list; any unique prefix works, e.g. '4dae' for proc_4dae56ca81f6), data (stdin text for write/submit or one-sentence purpose for handoff), timeout (seconds for wait, minimum 1), offset (log line offset), limit (max log lines, minimum 1), acknowledge (poll on an exited process to skip its notify_on_complete turn).
- handoff is subagents-only: transfers a running process started by the subagent to its parent agent, which receives the completion; subagent-owned processes are otherwise killed when the subagent finishes and their notifications never reach the parent.

## Concepts
- process_manage
- background terminal processes
- stdin handling
- subagent handoff
- process polling and logging

_Importance: 4 · Confidence: 1_
