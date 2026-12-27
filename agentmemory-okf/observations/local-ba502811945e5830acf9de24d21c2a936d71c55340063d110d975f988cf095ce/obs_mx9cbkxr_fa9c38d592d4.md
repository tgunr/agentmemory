---
type: discovery
title: Described process_manage terminal process tool
description: tool_describe returned capabilities for process_manage
resource: agentmemory://observation/obs_mx9cbkxr_fa9c38d592d4
tags: ["process management", "terminal background processes", "process_manage", "discovery"]
timestamp: 2026-12-04T18:51:58.527752+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

The agent described the process_manage tool to understand how to manage terminal background processes. It learned about process lifecycle actions, session-based result retrieval, stdin handling differences between write and submit, and handoff semantics for subagents. This enables controlled execution, monitoring, and termination of long-running terminal commands.

## Facts
- tool_describe called with names=["process_manage"], status ok, duration 1024ms
- process_manage supports actions: list, poll, log, wait, kill, write, submit, close, handoff
- session_id required for all actions except list; sourced from terminal background output
- submit appends Enter to stdin; write sends raw bytes without newline; close sends EOF
- Completed results retrievable by session_id up to 7 days, newest 64 per profile, rolling output tail
- handoff transfers a running process to the parent agent; subagent-owned processes are killed when the subagent finishes

## Concepts
- process management
- terminal background processes
- process_manage

_Importance: 5 · Confidence: 1_
