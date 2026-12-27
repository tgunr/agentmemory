---
type: CommandRun
title: Audit DXF sample preview coverage
description: Scanned DXF samples to find missing preview PNGs using ezdxf entity inspection
resource: agentmemory://observation/obs_mulp4gn1_cae2a3270e29
tags: ["DXF", "ezdxf", "CAD entity classification", "preview generation", "commandrun"]
timestamp: 2026-09-28T20:24:28.470174+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 3
confidence: 1
---
# Summary

A Python audit used ezdxf to classify DXF files by modelspace entity types and compare them against existing preview images. The result identifies 704 samples needing previews, dominated by files with spline or polyline entities.

## Facts
- Source directory: ~/Desktop/DXF/Samples/DXF
- Found 2267 original DXF files excluding _colorized.dxf; 1563 already have matching _preview.png and 704 are missing
- Missing files break down as 679 with spline/polyline entities, 22 INSERT-only, and 3 LINE-only without splines
- No DXF read failures were reported; entity types were inspected from each file's modelspace

## Concepts
- DXF
- ezdxf
- CAD entity classification
- preview generation

## Files
- `~/Desktop/DXF/Samples/DXF`

_Importance: 3 · Confidence: 1_
