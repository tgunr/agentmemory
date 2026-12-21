---
type: CommandRun
title: DXF entity digest across 8 sample files
description: Python ezdxf script measured exploded entities in DXF samples on Desktop
resource: agentmemory://observation/obs_mulg14ok_6bf4f6719802
tags: ["DXF", "ezdxf", "INSERT explosion", "entity type histogram", "closed entity ratio", "commandrun"]
timestamp: 2026-09-28T16:09:56.466005+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 4
confidence: 1
---
# Summary

The command ran a Python DXF analysis over eight sample files and printed one JSON object per file. Results show mixed LINE and SPLINE samples with high closed-entity ratios, except the all-LINE file.

## Facts
- Script used ezdxf.readfile and modelspace, then flattened top-level INSERT entities with explode, falling back to keeping the INSERT on failure.
- It computed total entity count, fraction with closed attribute true, and dxf type histogram after flattening.
- It processed these existing files if present: Path.home()/Desktop/DXF/Samples/DXF/1 LINE.dxf, 1.dxf, 10.dxf, 100.dxf, 1000.dxf, 1001.dxf, 1002.dxf, and 333.dxf.
- 1 LINE.dxf: 7046 entities, closed_ratio 0.0, all LINE.
- 1.dxf: 96 entities, closed_ratio 1.0, all SPLINE.
- 10.dxf: 310 entities, closed_ratio 0.9483870967741935, all SPLINE.
- 100.dxf: 228 entities, closed_ratio 1.0, all SPLINE.
- 1000.dxf: 136 entities, closed_ratio 1.0, all SPLINE.
- 1001.dxf: 204 entities, closed_ratio 0.9607843137254902, all SPLINE.
- 1002.dxf: 168 entities, closed_ratio 1.0, all SPLINE.
- 333.dxf: 134 entities, closed_ratio 1.0, all SPLINE.
- Missing files were skipped by an existence check; command exited with code 0 and no error output.

## Concepts
- DXF
- ezdxf
- INSERT explosion
- entity type histogram
- closed entity ratio

## Files
- `Path.home()/Desktop/DXF/Samples/DXF/1 LINE.dxf`
- `Path.home()/Desktop/DXF/Samples/DXF/1.dxf`
- `Path.home()/Desktop/DXF/Samples/DXF/10.dxf`
- `Path.home()/Desktop/DXF/Samples/DXF/100.dxf`
- `Path.home()/Desktop/DXF/Samples/DXF/1000.dxf`
- `Path.home()/Desktop/DXF/Samples/DXF/1001.dxf`
- `Path.home()/Desktop/DXF/Samples/DXF/1002.dxf`
- `Path.home()/Desktop/DXF/Samples/DXF/333.dxf`

_Importance: 4 · Confidence: 1_
