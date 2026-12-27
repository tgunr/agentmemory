---
type: Error
title: Memory add operation failed due to size limit
description: Attempting to store eviction working directory context exceeded 4096 char cap
resource: agentmemory://observation/obs_mue7w94d_fb99a68d23d2
tags: ["memory capacity limit", "macOS TCC permissions", "eviction file management", "error"]
timestamp: 2026-09-23T14:47:48.779874+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 4
confidence: 1
---
# Summary

A memory add operation for eviction working directory context failed because the memory store is near capacity at 4008/4096 chars. The entry about macOS TCC blocking SSH access to Documents and the Downloads/Eviction fallback directory was not stored. Existing entries must be removed or shortened before retrying.

## Facts
- Memory currently at 4,008/4,096 chars
- Adding entry would bring total to 4,264/4,096 chars (168 over limit)
- Operation was all-or-nothing; no changes applied
- Intended content: Remote SSH session cannot access /Users/davec/Documents due to macOS TCC; user confirmed local CLI works. Active working directory for eviction files is /Users/davec/Downloads/Eviction/ until Documents access is restored or user migrates folder locally.

## Concepts
- memory capacity limit
- macOS TCC permissions
- eviction file management

_Importance: 4 · Confidence: 1_
