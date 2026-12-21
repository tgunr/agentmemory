---
type: FileRead
title: Batch DXF classifier script read
description: Read /Users/davec/.hermes/skills/software-development/cad-pattern-classifier/scripts/batch_classify.py
resource: agentmemory://observation/obs_mulodglv_b36a457c2945
tags: ["DXF file classification", "ezdxf geometry digest", "CAD pattern recognition", "fileread"]
timestamp: 2026-09-28T20:03:28.717956+00:00
source: agentmemory
session_id: 20260928_142501_d2d441
importance: 5
confidence: 1
---
# Summary

Read a Python batch classification script for DXF CAD files that computes geometric digests (bbox, areas, insert handling) and assigns pattern labels using ezdxf. The script supports per-file JSON outputs and optional colorized preview variants. Content was truncated mid-file, so full logic is not yet captured.

## Facts
- File path: /Users/davec/.hermes/skills/software-development/cad-pattern-classifier/scripts/batch_classify.py
- Script batch-classifies DXF files using ezdxf and outputs digest/verdict JSON per input file
- Default labels: ornament, tile, mechanical_profile, toolpath, linework, sheet_drawing, artwork, unknown
- Key functions include flatten_inserts (explodes INSERT entities), bbox (bounding box with center padding), and estimate_areas (shoelace-area stats for closed LWPOLYLINE)
- CLI accepts DXF files, --outdir, --preview, and --taxonomy options
- File content was truncated after line 113

## Concepts
- DXF file classification
- ezdxf geometry digest
- CAD pattern recognition

## Files
- `/Users/davec/.hermes/skills/software-development/cad-pattern-classifier/scripts/batch_classify.py`

_Importance: 5 · Confidence: 1_
