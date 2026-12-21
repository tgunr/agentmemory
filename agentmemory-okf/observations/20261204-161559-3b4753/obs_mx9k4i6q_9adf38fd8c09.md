---
type: discovery
title: Retrieved schema for process_manage tool
description: tool_describe returned full parameter and action definitions for process_manage
resource: agentmemory://observation/obs_mx9k4i6q_9adf38fd8c09
tags: ["process_manage", "terminal background process management", "tool schema introspection", "process handoff", "discovery"]
timestamp: 2026-12-04T22:30:25.298924+00:00
source: agentmemory
session_id: 20261204_161559_3b4753
importance: 3
confidence: 1
---
# Summary

The agent inspected the process_manage tool via tool_describe, obtaining its complete schema for polling, waiting on, writing to, killing, and handing off terminal background processes. This matters because session-scoped process management with handoff semantics is a core primitive for long-running background work in this environment.

## Facts
- tool_describe was called with names=["process_manage"]; status ok, duration 1075 ms, no error
- process_manage actions: list, poll, log, wait, kill, write, submit, close, handoff
- submit appends Enter to stdin; write sends raw bytes without newline; close sends EOF
- Completed results remain retrievable by session_id for up to 7 days, newest 64 per profile, with rolling output tail
- handoff transfers a running process to the parent agent (subagents only); subagent-owned processes are killed on subagent finish if not handed off
- task_id: sa-0-5807cddf; tool_call_id: call_Dd1va068uJCKLR75AIsIh7H0; turn_id: 20261204_161559_3b4753:sa-0-5807cddf:73f20623

## Concepts
- process_manage
- terminal background process management
- tool schema introspection
- process handoff

_Importance: 3 · Confidence: 1_
