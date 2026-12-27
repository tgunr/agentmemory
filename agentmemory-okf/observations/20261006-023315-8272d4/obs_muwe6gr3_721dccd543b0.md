---
type: discovery
title: process_manage tool capabilities described
description: tool_describe returned full schema for process_manage
resource: agentmemory://observation/obs_muwe6gr3_721dccd543b0
tags: ["process_manage", "background terminal process management", "write vs submit stdin", "process handoff", "discovery"]
timestamp: 2026-10-06T08:03:34.091516+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 5
confidence: 1
---
# Summary

The agent invoked tool_describe on process_manage to learn its interface. The tool manages background terminal processes started with terminal(background=true), offering polling, logging, waiting, writing stdin, submitting input with newline, closing stdin, killing, and handing off processes to parent agents. Results are session-scoped and retrievable for up to 7 days with a rolling tail.

## Facts
- process_manage supports actions: list, poll, log, wait, kill, write, submit, close, handoff
- session_id accepts unique prefixes (e.g. '4dae' for proc_4dae56ca81f6); required except for 'list'
- write sends raw bytes without newline; submit appends Enter for answering prompts
- close sends EOF to stdin; kill terminates the process
- handoff transfers a running subagent-owned process to the parent agent with a one-sentence purpose in data
- completed results remain retrievable up to 7 days, newest 64 results per profile, with rolling output tail
- wait blocks until exit or timeout; timeout has minimum of 1 second
- log supports offset (default last 200 lines) and limit parameters

## Concepts
- process_manage
- background terminal process management
- write vs submit stdin
- process handoff

_Importance: 5 · Confidence: 1_
