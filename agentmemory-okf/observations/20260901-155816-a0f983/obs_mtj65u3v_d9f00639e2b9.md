---
type: file_edit
title: Narrow stale .md cleanup to managed prefixes
description: Patch to consolidate_conversations.py
resource: agentmemory://observation/obs_mtj65u3v_d9f00639e2b9
tags: ["file cleanup", "documentation consolidation", "prefix filtering", "adapter ownership", "file_edit"]
timestamp: 2026-09-01T21:18:25.191103+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 5
confidence: 1
---
# Summary

The patch scopes the stale .md removal in consolidate_conversations.py to only hermes__ and kilo__ prefixed files, preventing deletion of external-platform documentation owned by separate adapters. Lint passed successfully. A warning notes the file was previously read with offset/limit pagination.

## Facts
- Modified /Users/davec/.hermes/scripts/consolidate_conversations.py
- Changed cleanup condition from removing all .md files to only files starting with hermes__ or kilo__
- External-platform docs (grok__, claude__, abacus__, chatgft__, ...) are now preserved by other adapters
- Lint status: ok
- Warning: file was last read with partial view pagination; full re-read recommended before overwriting

## Concepts
- file cleanup
- documentation consolidation
- prefix filtering
- adapter ownership

## Files
- `/Users/davec/.hermes/scripts/consolidate_conversations.py`

_Importance: 5 · Confidence: 1_
