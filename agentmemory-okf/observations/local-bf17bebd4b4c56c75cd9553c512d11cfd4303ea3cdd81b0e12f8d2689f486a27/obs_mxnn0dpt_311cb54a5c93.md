---
type: Error
title: Memory update failed: capacity exceeded
description: Failed to apply patch operations to agent memory
resource: agentmemory://observation/obs_mxnn0dpt_311cb54a5c93
tags: ["memory management", "token limit", "batch operations", "error"]
timestamp: 2026-12-14T18:59:58.193790+00:00
source: agentmemory
session_id: local-bf17bebd4b4c56c75cd9553c512d11cfd4303ea3cdd81b0e12f8d2689f486a27
importance: 5
confidence: 1
---
# Summary

The attempt to update memory with account details and compaction info failed because the resulting size exceeds the maximum character limit. The system requires additional deletions or shorter patches to be included in the same batch to free up space.

## Facts
- Memory limit is 4,096 characters
- Requested updates would reach 4,159 characters
- Current memory usage is 4,092/4,096
- Batch operations are all-or-nothing; failed to apply any changes

## Concepts
- memory management
- token limit
- batch operations

_Importance: 5 · Confidence: 1_
