---
type: CommandRun
title: grep for write_tag_sidecar and derived_tags references
description: Searched imgtagplus/ Python files excluding tests and .pyc
resource: agentmemory://observation/obs_muqj0dly_9af93401b1d8
tags: ["derived_tags", "write_tag_sidecar", "sidecar file persistence", "tag metadata", "commandrun"]
timestamp: 2026-10-02T05:32:11.108771+00:00
source: agentmemory
session_id: 20261002_002841_3b850e
importance: 5
confidence: 1
---
# Summary

A terminal grep searched the imgtagplus package for references to write_tag_sidecar and derived_tags, excluding test files and compiled Python. Results show derived_tags is a Mapping[str, Any] | None parameter threaded through tags.py, server.py, metadata.py, and app.py, while write_tag_sidecar (defined in metadata.py:257) is the persistence function that writes derived_tags into sidecar JSON and is imported by server.py and app.py. This maps the tag derivation and sidecar-writing architecture across the codebase.

## Facts
- Command: grep -rn "write_tag_sidecar\|derived_tags" imgtagplus/ --include="*.py" | grep -v ".pyc" | grep -v test
- Exit code 0, no errors
- write_tag_sidecar is defined in imgtagplus/metadata.py:257 with parameter derived_tags: Mapping[str, Any] | None = None
- write_tag_sidecar is imported in imgtagplus/server.py:34 and imgtagplus/app.py:29
- derived_tags appears in imgtagplus/tags.py (lines 420, 432, 440, 525, 604, 610, 613, 648), server.py (lines 354, 376, 378), metadata.py (lines 8, 207, 287), and app.py (lines 50, 66, 85)
- server.py line 354 initializes sidecar["derived_tags"] = {}; line 376 calls write_tag_sidecar with derived_tags=sidecar.get("derived_tags")
- metadata.py line 287 persists derived_tags into the sidecar JSON payload

## Concepts
- derived_tags
- write_tag_sidecar
- sidecar file persistence
- tag metadata

## Files
- `imgtagplus/tags.py`
- `imgtagplus/server.py`
- `imgtagplus/metadata.py`
- `imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
