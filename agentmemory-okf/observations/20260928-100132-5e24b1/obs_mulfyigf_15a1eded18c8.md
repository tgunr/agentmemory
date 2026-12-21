---
type: FileRead
title: Read batch_classify.py DXF batch classification script
description: Python ezdxf CLI for per-file DXF digests and verdicts
resource: agentmemory://observation/obs_mulfyigf_15a1eded18c8
tags: ["DXF parsing", "ezdxf", "CAD pattern classification", "INSERT explosion", "geometry heuristics", "shoelace area", "JSON digests", "fileread"]
timestamp: 2026-09-28T16:07:54.349511+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 3
confidence: 1
---
# Summary

The agent read the batch classification script to understand how DXF files are converted into geometry features and labels. The script flattens INSERT entities, computes bounding boxes and closed-polyline areas, and is intended to emit per-file JSON digests and verdicts with optional previews. The truncation means the full decision logic remains unseen beyond the initial digest code.

## Facts
- Script path is /Users/davec/.hermes/skills/software-development/cad-pattern-classifier/scripts/batch_classify.py.
- It is a Python CLI that batch-classifies DXF files using ezdxf and ezdxf.math.Vec2, with usage python3 batch_classify.py file1.dxf file2.dxf [--outdir DIR] [--preview].
- Per input it is intended to write base_digest.json and base_verdict.json, plus optional colorized preview variants when --preview is used.
- Default labels are ornament, mechanical_profile, toolpath, sheet_drawing, artwork, and unknown.
- Label definitions include ornament for curvilinear repeating decorative motifs likely screen print/mold artwork/laser engrave fill; mechanical_profile for closed cut profiles with consistent line types likely machined/lasercut part outlines; toolpath for open/closed paths with jet/laser travel semantics likely CAM output; sheet_drawing for dimensions, text, blocks, and layers like DIM/CUT likely paper/deliverable drawing; artwork for freeform illustration-style vectors often engraved or UV printed; and unknown for insufficient geometry evidence.
- flatten_inserts expands INSERT entities in the modelspace via e.explode() and falls back to keeping the original entity if explosion raises an exception.
- bbox computes xmin/xmax/ymin/ymax/width/height from start/end points and expands center-based entities by +/-1000 in each axis; it returns None when no coordinate points are collected.
- estimate_areas computes areas only for closed LWPOLYLINE entities using shoelace-style area from Vec2 points and returns area_min, area_median, and area_max, defaulting to zero when no closed polylines exist.
- digest_file begins with ezdxf.readfile, obtains the modelspace, records the original entity list and flattened post-INSERT entity list, then counts entity types and closed/open entities.
- The read output was truncated after early helper and digest-file code around line 118, so later classification logic was not observed.

## Concepts
- DXF parsing
- ezdxf
- CAD pattern classification
- INSERT explosion
- geometry heuristics
- shoelace area
- JSON digests

## Files
- `/Users/davec/.hermes/skills/software-development/cad-pattern-classifier/scripts/batch_classify.py`

_Importance: 3 · Confidence: 1_
