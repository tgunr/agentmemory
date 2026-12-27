---
type: Error
title: Memory patch failed: empty content not allowed for patch
description: Attempted to remove AGENTMEMORY_AUTO_COMPRESS via patch with empty content
resource: agentmemory://observation/obs_mwuprxl2_427dfa21c863
tags: ["memory tool patch semantics", "all-or-nothing batch", "error"]
timestamp: 2026-11-24T13:12:03.782426+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 3
confidence: 1
---
# Summary

A patch operation on the memory store failed because an empty content string was supplied to remove a text span. The memory tool requires non-empty replacement content for patch; to remove text, the caller must patch a longer containing span or use 'remove' to delete the entire entry.

## Facts
- Tool: memory, target: memory, action: patch
- old_text was "AGENTMEMORY_AUTO_COMPRESS" with content set to empty string
- Error: content is required for patch; to drop text inside an entry, patch a longer span containing it; 'remove' deletes the whole entry
- No operations applied (batch is all-or-nothing)
- Memory usage at 4030/4096

## Concepts
- memory tool patch semantics
- all-or-nothing batch

_Importance: 3 · Confidence: 1_
