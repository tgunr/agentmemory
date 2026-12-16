---
type: CommandRun
title: Background data synchronization
description: Running rsync to copy agent memory to a temporary directory
resource: agentmemory://observation/obs_mxoqks4h_3a0a52e62a61
tags: ["rsync synchronization", "background process", "data scrubbing", "commandrun"]
timestamp: 2026-12-15T13:27:35.009530+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 4
confidence: 1
---
# Summary

A background process was initiated to synchronize the agent memory from a volume to a local temporary directory. This is likely being done to prepare for data scrubbing or local processing without blocking the main agent execution.

## Facts
- Command: mkdir -p /tmp/am-scrub && rsync -a --exclude node_modules /Volumes/ai/agentmemory/ /tmp/am-scrub/agentmemory/ && echo COPY_DONE && du -sh /tmp/am-scrub/agentmemory
- The process is running in the background (PID: 10061)
- The operation excludes node_modules to optimize transfer
- Notification is enabled upon completion

## Concepts
- rsync synchronization
- background process
- data scrubbing

## Files
- `/Volumes/ai/agentmemory/`
- `/tmp/am-scrub/agentmemory/`

_Importance: 4 · Confidence: 1_
