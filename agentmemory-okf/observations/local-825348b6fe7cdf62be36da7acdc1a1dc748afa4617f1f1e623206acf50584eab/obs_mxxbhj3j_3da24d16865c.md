---
type: FileRead
title: Read MCP session handler lines 1735-1800
description: src/freefall/server/session.py operation dispatch
resource: agentmemory://observation/obs_mxxbhj3j_3da24d16865c
tags: ["MCP server operation dispatch", "frame ring buffer", "session state management", "egress backend validation", "MCP プロトコル操作ディスパッチ", "fileread"]
timestamp: 2026-12-21T13:35:04.687525+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

Read lines 1735-1800 of the Freefall session server, revealing the MCP operation dispatch logic. The code manages frame freshness, mode validation, task lifecycle, and egress backend validation, showing how the server mediates between MCP clients and the brain/frame ring subsystems.

## Facts
- Command: sed -n '1735,1800p' src/freefall/server/session.py in /Users/davec/Work/freefall
- Handles MCP operations: act, observe, decide, tasks, task_status, set_mode, stop, run_task
- act/observe/decide raise ValueError when frames_held is set (stale frame protection)
- observe waits for ring frame, returns jpeg/seq/label/mode/tasks
- run_task validates provider/decider via egress.check before starting task
- task_status rejects ids from other app sessions or brain processes

## Concepts
- MCP server operation dispatch
- frame ring buffer
- session state management
- egress backend validation
- MCP プロトコル操作ディスパッチ

## Files
- `src/freefall/server/session.py`

_Importance: 5 · Confidence: 1_
