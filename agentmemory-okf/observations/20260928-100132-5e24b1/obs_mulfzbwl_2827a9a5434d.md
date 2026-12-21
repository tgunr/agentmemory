---
type: file_write
title: Created batch DXF classification script
description: New script for local DXF geometry analysis and JSON verdicts
resource: agentmemory://observation/obs_mulfzbwl_2827a9a5434d
tags: ["DXF classification", "ezdxf", "geometry analysis", "INSERT explosion", "closed polyline area estimation", "JSON verdicts", "file_write"]
timestamp: 2026-09-28T16:08:32.513495+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 5
confidence: 1
---
# Summary

A new batch DXF classifier script was created to analyze CAD files locally with ezdxf and emit digest and verdict JSON per input. The tool supports preview output and a custom taxonomy, making it useful for categorizing DXF contents such as ornaments, tiles, mechanical profiles, toolpaths, linework, sheet drawings, and artwork.

## Facts
- Wrote 10835-byte Python script at /Users/davec/.hermes/skills/software-development/cad-pattern-classifier/scripts/batch_classify.py; lint status ok and write verified.
- CLI usage: python3 batch_classify.py file1.dxf file2.dxf [--outdir DIR] [--preview] [--taxonomy LABELS].
- Per input file it writes <base>_digest.json and <base>_verdict.json; --preview also produces optional colorized variants.
- Default labels are ornament, tile, mechanical_profile, toolpath, linework, sheet_drawing, artwork, and unknown.
- Implementation uses ezdxf, explodes INSERT entities, computes bounding boxes, estimates closed LWPOLYLINE areas via shoelace formula, and builds digests and verdicts from geometry.

## Concepts
- DXF classification
- ezdxf
- geometry analysis
- INSERT explosion
- closed polyline area estimation
- JSON verdicts

## Files
- `/Users/davec/.hermes/skills/software-development/cad-pattern-classifier/scripts/batch_classify.py`

_Importance: 5 · Confidence: 1_
