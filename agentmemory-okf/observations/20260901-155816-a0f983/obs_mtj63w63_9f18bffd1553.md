---
type: CommandRun
title: Surveyed OKF bundle directory and inspecting skip logic in indexing script
description: Counted markdown files, listed source prefix distribution, and grepped skip/filter patterns in okf_to_agentmemory.py
resource: agentmemory://observation/obs_mtj63w63_9f18bffd1553
tags: ["markdown file inventory", "idempotent indexing", "skip logic / mtime check", "okf_to_agentmemory.py", "commandrun"]
timestamp: 2026-09-01T21:16:54.551659+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to count markdown files in the consolidated OKF bundle (2189 total) and break down file prefixes by source (hermes dominant at 1082). Also inspected ~/.hermes/scripts/okf_to_agentmemory.py for skip/filter/exclude/continue patterns, revealing idempotency logic that skips unchanged docs by mtime and avoids duplicating already-indexed content.

## Facts
- 2189 markdown files exist in ~/data/consolidated-okf/bundle
- Directory prefix file counts: abacus 432, chatgpt 406, hermes 1082, index 1, kilo 268
- okf_to_agentmemory.py skip/idempotency logic appears at lines 15, 184, 197, 208-209, 212, 215-217, 223
- Indexing stats tracked: indexed, skipped, failed, total
- Skip conditions include unchanged mtime and content already indexed

## Concepts
- markdown file inventory
- idempotent indexing
- skip logic / mtime check
- okf_to_agentmemory.py

## Files
- `/Users/davec/data/consolidated-okf/bundle`
- `~/.hermes/scripts/okf_to_agentmemory.py`

_Importance: 5 · Confidence: 1_
