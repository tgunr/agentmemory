---
type: Error
title: Memory patch failed: missing content
description: Attempted to patch a memory entry for old_text "kilo-auto/small"
resource: agentmemory://observation/obs_mwusex7h_1afcf5369c7c
tags: ["memory patch", "operation validation", "all-or-nothing batch", "error"]
timestamp: 2026-11-24T14:25:55.613629+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 2
confidence: 1
---
# Summary

The agent attempted a memory patch but supplied an empty content field, so the operation was rejected. Because memory edits are all-or-nothing, no changes were made.

## Facts
- Tool call used memory with target "memory" and one patch operation.
- The patch operation had old_text "kilo-auto/small" but empty/missing content.
- Error: content is required for the patch operation's new text; no operations were applied because the batch is all-or-nothing.
- To remove text, patch a longer span containing it or use remove; memory usage reported 4,030/4,096.

## Concepts
- memory patch
- operation validation
- all-or-nothing batch

_Importance: 2 · Confidence: 1_
