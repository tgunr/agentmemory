---
type: CommandRun
title: Duplicate memory file cleanup removed 5 duplicates
description: Deduplicated .md files in agentmemory by am_session ID
resource: agentmemory://observation/obs_mtg0rgc9_2df7c556ddff
tags: ["memory file deduplication", "session ID deduplication", "agent memory cleanup", "commandrun"]
timestamp: 2026-08-30T16:23:57.556372+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 5
confidence: 1
---
# Summary

A cleanup command scanned all .md files in the agentmemory directory, identified duplicates sharing the same am_session ID in their headers, and removed 5 timestamp-named duplicates while preserving the corresponding slug-named files. The memory store now contains 56 unique files.

## Facts
- Working directory: ~/.startup/basic-memory/summary/agentmemory
- Python script grouped .md files by am_session ID extracted from first 500 bytes of each file
- 5 duplicate files removed, keeping slug-named (longer, readable) variants over sid-named (timestamp) variants
- Removed: 20260613_090729_23008600.md, 20260718_061804_159701.md, 20260718_084855_083384.md, 20260717_190757_299949.md, 20260718_081548_174516.md
- Final count after cleanup: 56 .md files

## Concepts
- memory file deduplication
- session ID deduplication
- agent memory cleanup

## Files
- `~/.startup/basic-memory/summary/agentmemory`

_Importance: 5 · Confidence: 1_
