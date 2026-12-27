---
type: Error
title: Memory full: cannot add iMessage evidence entry
description: post_tool_call hook, memory tool add action rejected at 4044/4096 chars
resource: agentmemory://observation/obs_mu5prwvs_4436eaef0c92
tags: ["iMessage evidence extraction", "attributedBody decoding", "memory consolidation", "NSAttributedString binary blobs", "error"]
timestamp: 2026-09-17T15:58:23.792644+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 5
confidence: 1
---
# Summary

A memory add was rejected because the memory store is nearly full (4,044 of 4,096 chars). The entry to add concerned iMessage evidence extraction, noting imessage-exporter reliably decodes attributedBody while custom Python scripts typically fail on Apple's binary NSAttributedString blobs. Before retrying, overlapping or stale entries must be merged or removed.

## Facts
- Memory usage: 4,044/4,096 chars; adding the 182-char iMessage entry would exceed the limit.
- Failed entry content: imessage-exporter is the reliable path for attributedBody decoding; custom Python scripts almost always fail on Apple's binary NSAttributedString blobs.
- System instruction: consolidate now using 'replace' to merge overlapping entries or 'remove' stale entries, then retry the add in this turn.

## Concepts
- iMessage evidence extraction
- attributedBody decoding
- memory consolidation
- NSAttributedString binary blobs

## Files
- `memory`

_Importance: 5 · Confidence: 1_
