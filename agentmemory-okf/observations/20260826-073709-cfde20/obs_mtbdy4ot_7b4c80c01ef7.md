---
type: file_edit
title: Update python-examine skill documentation
description: Refining the pitfall warning for process inspection
resource: agentmemory://observation/obs_mtbdy4ot_7b4c80c01ef7
tags: ["process inspection", "ps command", "awk filtering", "command line piping", "file_edit"]
timestamp: 2026-08-27T10:34:13.176553+00:00
source: agentmemory
session_id: 20260826_073709_cfde20
importance: 3
confidence: 1
---
# Summary

The documentation for the 'python-examine' skill was patched to provide more accurate guidance on process filtering. It clarifies the distinction between live process inspection via ps and static file searching.

## Facts
- Updated the warning to discourage pre-filtering with grep for 'python' before awk.
- Clarified that piping through sort/head is acceptable.
- Emphasized that this recipe is for live ps snapshots, not file searches.
- Advised using search_files or read_file for content/file lookups instead.

## Concepts
- process inspection
- ps command
- awk filtering
- command line piping

## Files
- `SKILL.md`

_Importance: 3 · Confidence: 1_
