---
type: FileRead
title: View cad-pattern-classifier skill: batch_classify.py
description: scripts/batch_classify.py — DXF pattern classifier digest tool
resource: agentmemory://observation/obs_mulpjlp3_d3085b047adf
tags: ["DXF classification", "ezdxf", "geometry digest", "CAD pattern classifier", "fileread"]
timestamp: 2026-09-28T20:36:14.858248+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 4
confidence: 1
---
# Summary

Inspected the cad-pattern-classifier skill's main script to understand its DXF ingestion and digest pipeline. It parses DXF geometry with ezdxf, explodes inserts, computes bounding boxes and closed-polyline area statistics, then (per truncated view) produces per-file digest and verdict JSON outputs. The visible portion establishes the label taxonomy and core geometric feature extraction.

## Facts
- Skill name: cad-pattern-classifier; entry file: scripts/batch_classify.py
- Python 3 script using ezdxf to read DXF files and emit <base>_digest.json and <base>_verdict.json per input
- Supports CLI flags: --outdir DIR, --preview, --taxonomy LABELS
- Default labels: ornament, tile, mechanical_profile, toolpath, linework, sheet_drawing, artwork, unknown
- flatten_inserts explodes INSERT entities via e.explode() with fallback
- bbox aggregates start/end points plus center-based 1000-unit extents for arc/circle entities
- estimate_areas computes shoelace area min/median/max for closed LWPOLYLINEs only
- digest_file reads file, flattens inserts, counts entity types and closed entities
- Content was truncated mid-function; remaining digest logic not fully visible

## Concepts
- DXF classification
- ezdxf
- geometry digest
- CAD pattern classifier

## Files
- `scripts/batch_classify.py`

_Importance: 4 · Confidence: 1_
