---
type: CommandRun
title: DXF entity statistics for six sample drawings
description: Python ezdxf inspection exploded INSERTs and counted modelspace entities
resource: agentmemory://observation/obs_mulfycsc_ae1b091bf213
tags: ["DXF entity inspection", "ezdxf Python library", "INSERT block explosion", "entity type counting", "closed entity ratio", "modelspace entity counts", "DXF layers", "commandrun"]
timestamp: 2026-09-28T16:07:47.002810+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 4
confidence: 1
---
# Summary

A terminal script analyzed six DXF samples with ezdxf, expanding INSERT blocks and summarizing entity composition. The results show one line-only file and five spline-only files, with closed-loop ratios near or at 1 for the spline files.

## Facts
- Command used ezdxf.readfile, flattened INSERT entities by exploding them, and reported entity type counts, totals, closed ratios, and layer names for six DXF files under Desktop/DXF/Samples/DXF.
- 1 LINE.dxf contains 7046 LINE entities and no other entity types; total 7046, closed_ratio 0.0, layers 0 and Defpoints.
- 10.dxf contains 310 SPLINE entities; total 310, closed_ratio 0.9483870967741935, layers 0, Layer 2, and Defpoints.
- 100.dxf contains 228 SPLINE entities; total 228, closed_ratio 1.0, layers 0, Layer 1, and Defpoints.
- 1000.dxf contains 136 SPLINE entities; total 136, closed_ratio 1.0, layers 0, Layer 1, and Defpoints.
- 1001.dxf contains 204 SPLINE entities; total 204, closed_ratio 0.9607843137254902, layers 0, Layer 1, and Defpoints.
- 1002.dxf contains 168 SPLINE entities; total 168, closed_ratio 1.0, layers 0, Layer 1, and Defpoints.
- closed_ratio was derived from entities with a closed attribute true after INSERT expansion. The output showed no HATCH, DIMENSION, MTEXT/TEXT, LWPOLYLINE, CIRCLE, or ARC entities in any of the six files.
- Command completed with exit code 0.

## Concepts
- DXF entity inspection
- ezdxf Python library
- INSERT block explosion
- entity type counting
- closed entity ratio
- modelspace entity counts
- DXF layers

## Files
- `~/Desktop/DXF/Samples/DXF/1 LINE.dxf`
- `~/Desktop/DXF/Samples/DXF/10.dxf`
- `~/Desktop/DXF/Samples/DXF/100.dxf`
- `~/Desktop/DXF/Samples/DXF/1000.dxf`
- `~/Desktop/DXF/Samples/DXF/1001.dxf`
- `~/Desktop/DXF/Samples/DXF/1002.dxf`

_Importance: 4 · Confidence: 1_
