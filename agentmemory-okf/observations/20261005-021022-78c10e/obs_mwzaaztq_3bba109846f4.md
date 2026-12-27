---
type: Error
title: Memory tool call rejected for missing top-level target
description: Batched memory operations failed validation
resource: agentmemory://observation/obs_mwzaaztq_3bba109846f4
tags: ["memory tool API usage", "top-level target parameter", "error"]
timestamp: 2026-11-27T17:57:50.174286+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 2
confidence: 1
---
# Summary

A batched memory operation failed because target was placed inside each operation instead of at the top level. No changes were written or staged. The intended edits included removing stale entries about background apps, shared-skills paths, desktop rebuild command, and JEV aux LLM cap, plus adding new facts about the imgtagplus project, an APFS resource-deadlock quirk on sample files, and an OSError handling fix in metadata.py.

## Facts
- Tool: memory, status: error, duration 1ms
- Error: Missing required target. Retry with target='memory' or target='user' at the top level.
- For a batch, remove target from every operation; use separate calls for different stores.
- Nothing was written or staged.
- Operations included 4 patches removing old text and 3 adds (imgtagplus project info, APFS deadlock quirk, metadata.py OSError fix).

## Concepts
- memory tool API usage
- top-level target parameter

## Files
- `/Users/davec/Desktop/DXF/imgtagplus`

_Importance: 2 · Confidence: 1_
