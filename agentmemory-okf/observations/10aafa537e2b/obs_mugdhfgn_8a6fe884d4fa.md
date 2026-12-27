---
type: file_edit
title: Remove unused KW_ONLY import from dataclasses
description: agent/moa_loop.py import cleanup
resource: agentmemory://observation/obs_mugdhfgn_8a6fe884d4fa
tags: ["Python imports", "dead code removal", "dataclasses", "file_edit"]
timestamp: 2026-09-25T02:59:47.204866+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 3
confidence: 1
---
# Summary

Removed the unused KW_ONLY name from a dataclasses import in agent/moa_loop.py. The patch was applied successfully and passed linting, cleaning up an unnecessary import.

## Facts
- Removed KW_ONLY from `from dataclasses import KW_ONLY, dataclass, replace` in /Users/davec/.hermes/hermes-agent/agent/moa_loop.py
- New import line: `from dataclasses import dataclass, replace`
- Patch applied successfully; lint status ok
- Warning: file was previously read with partial/paginated view

## Concepts
- Python imports
- dead code removal
- dataclasses

## Files
- `/Users/davec/.hermes/hermes-agent/agent/moa_loop.py`

_Importance: 3 · Confidence: 1_
