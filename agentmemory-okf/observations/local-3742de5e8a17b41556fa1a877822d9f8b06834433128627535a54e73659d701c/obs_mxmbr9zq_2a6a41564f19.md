---
type: Error
title: Skill creation failed: description too long
description: Batch create for raster-to-cut-file aborted with rollback
resource: agentmemory://observation/obs_mxmbr9zq_2a6a41564f19
tags: ["skill description length limit", "skill index constraints", "CNC/laser cut files", "raster-to-vector tracing", "error"]
timestamp: 2026-12-13T20:57:11.510431+00:00
source: agentmemory
session_id: local-3742de5e8a17b41556fa1a877822d9f8b06834433128627535a54e73659d701c
importance: 5
confidence: 1
---
# Summary

A skill-creation batch attempted to create raster-to-cut-file with a 63-character description. The skill index enforces a 60-character one-sentence description and clips longer text, so the create operation failed. The entire batch was aborted and every touched skill was rolled back.

## Facts
- operation[0] was a create for skill 'raster-to-cut-file' and failed before the batch completed.
- The provided skill description was 63 characters, exceeding the 60-character skill index limit.
- The index requires one sentence, trigger first, ending with a period, without repeating the category name, and clips anything longer.
- The intended skill scope was turning raster art into cut-ready DXF/SVG/PDF for CNC/laser silhouette panels.
- The batch was aborted and all touched skills were rolled back.

## Concepts
- skill description length limit
- skill index constraints
- CNC/laser cut files
- raster-to-vector tracing

## Files
- `scripts/series_baseline.py`
- `scripts/clean_cut.py`
- `scripts/trace_dxf.py`

_Importance: 5 · Confidence: 1_
