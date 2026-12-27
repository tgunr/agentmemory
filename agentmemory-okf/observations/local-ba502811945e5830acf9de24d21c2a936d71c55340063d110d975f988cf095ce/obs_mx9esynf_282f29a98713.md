---
type: discovery
title: Described process_manage tool
description: tool_describe returned schema for background process management
resource: agentmemory://observation/obs_mx9esynf_282f29a98713
tags: ["process_manage tool", "terminal background process management", "tool schema discovery", "discovery"]
timestamp: 2026-12-04T20:01:28.683415+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 3
confidence: 1
---
# Summary

A tool_describe call inspected the process_manage tool, revealing its full parameter schema and supported actions for managing terminal background processes. The output clarifies how to poll, wait on, write input to, submit prompts to, close, or kill processes, and how subagents can handoff running processes to their parent. This matters for any future interaction with background terminal processes in this environment.

## Facts
- tool_describe call with names=["process_manage"] returned OK in 616ms
- process_manage supports actions: list, poll, log, wait, kill, write, submit, close, handoff
- Completed process results remain retrievable by session_id for up to 7 days, newest 64 per profile
- submit appends Enter to stdin; write sends raw bytes without newline
- handoff is subagent-only; transfers a running process to the parent agent with a one-sentence purpose

## Concepts
- process_manage tool
- terminal background process management
- tool schema discovery

_Importance: 3 · Confidence: 1_
