---
type: CommandRun
title: Staged CLI changes add --no-vector and --vector-px flags
description: imgtagplus/cli.py argparse additions for SVG/DXF rasterization control
resource: agentmemory://observation/obs_mupxtd8p_c5527f82542e
tags: ["argparse", "SVG rasterization", "DXF rasterization", "CLI flags", "commandrun"]
timestamp: 2026-10-01T19:38:52.101605+00:00
source: agentmemory
session_id: 20261001_141756_f51cea
importance: 5
confidence: 1
---
# Summary

Inspected the staged diff of imgtagplus/cli.py, which adds two new argparse options to build_parser: --no-vector to skip SVG/DXF vector drawings and --vector-px to set the longest raster side in pixels (default 1024). These flags control SVG/DXF rasterization behavior during tagging.

## Facts
- Added --no-vector store_true flag (default False) to skip SVG/DXF vector drawings instead of rasterizing and tagging them.
- Added --vector-px int argument (default 1024) controlling longest raster side in pixels when converting SVG/DXF drawings.
- Changes are staged in git (diff --cached) in imgtagplus/cli.py at build_parser around line 387.

## Concepts
- argparse
- SVG rasterization
- DXF rasterization
- CLI flags

## Files
- `imgtagplus/cli.py`

_Importance: 5 · Confidence: 1_
