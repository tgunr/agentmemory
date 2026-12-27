---
type: discovery
title: Described process_manage tool capabilities
description: tool_describe call returning process management API details
resource: agentmemory://observation/obs_my1ckbh3_09f0ce3ec36f
tags: ["process management", "terminal background processes", "tool_describe", "handoff subagents", "session_id", "discovery"]
timestamp: 2026-12-24T09:16:19.095068+00:00
source: agentmemory
session_id: local-403be1c611477896aee643b9fc15fe88751fa0147c8423fea7f95654f2270499
importance: 3
confidence: 1
---
# Summary

The agent inspected the process_manage tool via tool_describe to learn how to manage background terminal processes. The returned schema covers polling, waiting, killing, writing input, submitting prompts, and handing off processes to parent agents, with completed results cached by session_id for up to 7 days.

## Facts
- tool_describe was called with names=["process_manage"], status ok, duration 11ms, no error
- process_manage supports actions: list, poll, log, wait, kill, write, submit, close, handoff
- session_id is required except for 'list'; any unique prefix of the background process id works
- Completed results remain retrievable by session_id for up to 7 days, newest 64 per profile, with rolling output tail
- submit appends Enter to stdin (for answering prompts); write sends raw bytes with no newline
- handoff is subagents only; transfers a running process to the parent agent with a one-sentence purpose
- Subagent-owned processes are killed when the subagent finishes and their notifications never reach the parent

## Concepts
- process management
- terminal background processes
- tool_describe
- handoff subagents
- session_id

_Importance: 3 · Confidence: 1_
