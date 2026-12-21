---
type: Error
title: Memory add failed due to invalid target
description: Attempt to add memory for target 'agentmemory'
resource: agentmemory://observation/obs_mtsvmnkf_16ec41280149
tags: ["memory target validation", "memory storage API", "error"]
timestamp: 2026-09-08T16:21:15.848063+00:00
source: agentmemory
session_id: 20260908_100109_7c2af9
importance: 1
confidence: 0.9
---
# Summary

The memory persistence request was rejected because the target agentmemory is not recognized. Valid memory targets are memory and user, so the operation did not persist anything.

## Facts
- Tool call was memory with action add and target agentmemory.
- Response success false with error "Invalid memory target 'agentmemory'. Use 'memory' or 'user'."

## Concepts
- memory target validation
- memory storage API

_Importance: 1 · Confidence: 0.9_
