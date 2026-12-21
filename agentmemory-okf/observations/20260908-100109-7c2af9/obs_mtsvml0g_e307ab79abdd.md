---
type: Error
title: Memory tool call failed with unknown action
description: Attempt to update user memory was rejected
resource: agentmemory://observation/obs_mtsvml0g_e307ab79abdd
tags: ["memory tool", "user memory", "action validation error", "error"]
timestamp: 2026-09-08T16:21:12.523814+00:00
source: agentmemory
session_id: 20260908_100109_7c2af9
importance: 1
confidence: 1
---
# Summary

An attempt to perform a user-memory operation was made, but the tool received no valid action and returned an error. The memory write was not completed.

## Facts
- Memory tool target was "user".
- The tool returned an error: Unknown action 'None'. Use: add, replace, remove.
- The memory operation did not succeed (success: false).

## Concepts
- memory tool
- user memory
- action validation error

_Importance: 1 · Confidence: 1_
