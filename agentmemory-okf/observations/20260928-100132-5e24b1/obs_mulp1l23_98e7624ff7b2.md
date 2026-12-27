---
type: discovery
title: DXF preview coverage: 2267 originals, 704 missing previews
description: Sample of 40 missing files shows many are unsupported entity types
resource: agentmemory://observation/obs_mulp1l23_98e7624ff7b2
tags: ["DXF preview generation", "entity type support matrix", "discovery"]
timestamp: 2026-09-28T20:22:14.218493+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 4
confidence: 1
---
# Summary

Inspected the DXF sample directory to assess missing preview coverage. Most of the 704 missing previews are files whose content (INSERT blocks, LINE entities) isn't handled by the preview generator, while the remainder contain supported SPLINE/POLYLINE geometry. This explains the gap: unsupported entity types dominate the missing set.

## Facts
- 2267 original DXF files, 704 missing _preview.png
- Sampled 40 missing files: 21 INSERT-only, 3 LINE-only/TEXT, 15 SPLINE/POLYLINE-based
- Preview generator only supports SPLINE, LWPOLYLINE, POLYLINE entity types
- INSERT-only and LINE-only files are not previewable by current tooling

## Concepts
- DXF preview generation
- entity type support matrix

## Files
- `~/Desktop/DXF/Samples/DXF`

_Importance: 4 · Confidence: 1_
