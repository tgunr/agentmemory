---
type: file_edit
title: Update perforated mask script path in AGENTS.md
description: Correcting absolute path to relative path for mask generator
resource: agentmemory://observation/obs_mshj8vcb_46fb531c00d5
tags: ["documentation update", "relative paths", "file_edit"]
timestamp: 2026-08-06T13:09:27.080209+00:00
source: agentmemory
session_id: 20260806_080449_9e650f
importance: 3
confidence: 0.9
---
# Summary

The documentation in AGENTS.md was updated to reflect the correct relative location of the perforated mask generator script. This prevents broken links/references when the project is accessed from different environments.

## Facts
- The path for the perforated mask generator was changed from `/Volumes/AI/perforated_mask.py` to `scripts/perforated_mask.py`
- The change ensures the documentation uses a relative workspace path instead of a specific volume path

## Concepts
- documentation update
- relative paths

## Files
- `/Volumes/projects/uv/Camera Grid/AGENTS.md`

_Importance: 3 · Confidence: 0.9_
