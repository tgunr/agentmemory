---
type: file_edit
title: Added --no-vector and --vector-px CLI arguments
description: Modified imgtagplus/cli.py argument parser
resource: agentmemory://observation/obs_mupwq8iz_ca784105e023
tags: ["argparse CLI argument definition", "SVG/DXF vector drawing rasterization", "file_edit"]
timestamp: 2026-10-01T19:08:26.405884+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

A patch added two new CLI arguments to imgtagplus/cli.py: --no-vector to bypass vector drawing rasterization, and --vector-px to control the raster resolution for SVG/DXF conversion (default 1024px). The existing --input-timeout argument was left intact. The edit applied cleanly with no lint errors.

## Facts
- File modified: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py
- Added --no-vector argument (store_true, default=False) to skip SVG/DXF vector drawings instead of rasterizing
- Added --vector-px argument (type=int, default=1024) for longest raster side when converting SVG/DXF drawings
- --input-timeout argument already existed and was unchanged
- Patch applied successfully; lint status ok

## Concepts
- argparse CLI argument definition
- SVG/DXF vector drawing rasterization

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 5 · Confidence: 1_
