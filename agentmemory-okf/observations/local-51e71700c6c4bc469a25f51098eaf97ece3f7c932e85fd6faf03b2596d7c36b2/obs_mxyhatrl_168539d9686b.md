---
type: discovery
title: Described process_manage tool schema and actions
description: tool_describe call returned process_manage capabilities for background terminal process control
resource: agentmemory://observation/obs_mxyhatrl_168539d9686b
tags: ["process_manage", "background process management", "tool_describe", "handoff (subagents)", "session_id", "discovery"]
timestamp: 2026-12-22T09:05:35.793472+00:00
source: agentmemory
session_id: local-51e71700c6c4bc469a25f51098eaf97ece3f7c932e85fd6faf03b2596d7c36b2
importance: 4
confidence: 1
---
# Summary

The agent invoked tool_describe on process_manage to inspect its parameter schema and behavior. The output documents how to poll, wait on, write to, submit input to, close, kill, and handoff background terminal processes, including session_id-based retrieval for up to 7 days and subagent handoff semantics where owned processes terminate when the subagent ends.

## Facts
- tool_name: tool_describe; target: process_manage
- Supported actions: list, poll, log, wait, kill, write, submit, close, handoff
- session_id identifies background processes; any unique prefix works; required except for 'list'
- submit appends Enter to stdin; write sends raw bytes without newline; close sends EOF
- Completed results remain retrievable by session_id up to 7 days, newest 64 results per profile
- handoff transfers a running subagent process to the parent agent with a one-sentence purpose; subagent-owned processes are killed when the subagent finishes
- Call duration 105 ms; status ok; no error

## Concepts
- process_manage
- background process management
- tool_describe
- handoff (subagents)
- session_id

_Importance: 4 · Confidence: 1_
