---
type: discovery
title: process_manage tool capabilities described
description: tool_describe returned full schema and behavior for process_manage
resource: agentmemory://observation/obs_muqjlqsd_ee41f4fd63ec
tags: ["background process management", "terminal process control", "session_id", "discovery"]
timestamp: 2026-10-02T05:48:47.963982+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

Discovered the process_manage tool's full capability set via tool_describe. The tool manages background terminal processes with polling, logging, waiting, killing, and stdin writing. It supports session-based result retrieval for 7 days and allows subagents to hand off running processes to their parent agent.

## Facts
- process_manage polls, waits on, or kills background terminal processes from terminal(background=true)
- Supported actions: list, poll, log, wait, kill, write, submit, close, handoff
- Completed results remain retrievable by session_id for up to 7 days, newest 64 results per profile
- submit appends Enter to stdin; write sends raw bytes without newline
- handoff (subagents only) transfers a running process to the parent agent with a one-sentence purpose
- Subagent-owned processes are killed when the subagent finishes and their notifications never reach the parent

## Concepts
- background process management
- terminal process control
- session_id

_Importance: 5 · Confidence: 1_
