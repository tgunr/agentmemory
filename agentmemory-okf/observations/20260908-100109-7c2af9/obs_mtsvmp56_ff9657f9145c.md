---
type: Error
title: Memory tool call failed: unknown action 'None'
description: Attempt to invoke memory tool targeting "memory" with a missing/None action parameter
resource: agentmemory://observation/obs_mtsvmp56_ff9657f9145c
tags: ["memory tool", "action parameter", "tool invocation error", "error"]
timestamp: 2026-09-08T16:21:17.895326+00:00
source: agentmemory
session_id: 20260908_100109_7c2af9
importance: 2
confidence: 1
---
# Summary

The agent attempted a memory tool call but omitted or failed to resolve the action parameter, so the tool rejected it as an unknown action. This indicates a memory write/retrieval invocation issue rather than a system failure.

## Facts
- Tool invoked with target "memory" but action was None, producing error: "Unknown action 'None'. Use: add, replace, remove"
- Valid memory tool actions are add, replace, and remove
- The invocation failed with success: false

## Concepts
- memory tool
- action parameter
- tool invocation error

_Importance: 2 · Confidence: 1_
