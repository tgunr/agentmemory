---
type: CommandRun
title: Inspect apply_feedback_at_scan and scanner image extensions
description: imgtagplus fork tags.py and scanner.py grep results
resource: agentmemory://observation/obs_muqjkmmx_d6504c748775
tags: ["scan-time feedback merging", "image file extension filtering", ".svg/.dxf support", "commandrun"]
timestamp: 2026-10-02T05:47:55.925752+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

The agent inspected scan-time feedback handling and image extension recognition in the imgtagplus fork. apply_feedback_at_scan merges user-confirmed axes, deletions, and overrides into freshly derived tags without mutating the input. The scanner recognizes .svg and .dxf as image extensions and filters discovered files by suffix.

## Facts
- apply_feedback_at_scan defined at imgtagplus/tags.py line 602 with signature (feedback, derived_tags) -> dict[str, dict[str, Any]]
- Function merges persisted feedback into derived tags at scan time: confirmed axes win outright, deletions suppress tags, overrides replace values
- derived_tags are never mutated in place; returns merged tags via merge_tags
- scanner.py IMAGE_EXTENSIONS set at line 17-20 includes .svg and .dxf as vector drawing formats
- scanner.py line 54 skips paths whose suffix is not in IMAGE_EXTENSIONS; line 70 includes files matching IMAGE_EXTENSIONS

## Concepts
- scan-time feedback merging
- image file extension filtering
- .svg/.dxf support

## Files
- `imgtagplus/tags.py`
- `imgtagplus/scanner.py`

_Importance: 5 · Confidence: 1_
