---
type: discovery
title: process_manage tool description retrieved
description: Background terminal process management tool capabilities
resource: agentmemory://observation/obs_mxudp94m_349d9eaf9a8c
tags: ["background process management", "terminal session control", "discovery"]
timestamp: 2026-12-19T12:13:45.718961+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 2
confidence: 1
---
# Summary

A tool_describe call returned the full specification for process_manage, which handles polling, waiting, killing, and sending input to background terminal processes. It supports both raw byte writes and Enter-appending submits, plus subagent handoff to parent agents.

## Facts
- Tool "process_manage" manages background (background=true) terminal processes
- Actions: list, poll, log, wait, kill, write, submit, close, handoff
- Completed results retrievable by session_id up to 7 days (newest 64 per profile, rolling output tail)
- poll returns status + new output; log returns full output paged; wait blocks until exit or timeout
- submit appends Enter (for answering prompts); write sends raw bytes with no newline; close sends EOF stdin
- handoff (subagents only) transfers a running process to parent agent; subagent-owned processes otherwise killed on subagent completion
- session_id required except for list; optional params: data, timeout, offset, acknowledge, limit

## Concepts
- background process management
- terminal session control

_Importance: 2 · Confidence: 1_
