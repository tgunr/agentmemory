---
type: CommandRun
title: Analyzed 702 missing DXF preview files
description: Copied L10 assets and scanned the DXF sample directory for missing previews
resource: agentmemory://observation/obs_mulpeocp_5c93ad19ed8d
tags: ["DXF", "ezdxf", "SPLINE", "LWPOLYLINE", "POLYLINE", "preview generation", "commandrun"]
timestamp: 2026-09-28T20:32:24.992965+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 3
confidence: 1
---
# Summary

The command copied the L10 preview, colorized DXF, and print assets into the sample directory, then checked which DXF files lacked previews. It found 702 missing previews, with most involving spline or polyline entities and a small number containing only inserts or simple lines. This establishes the scope of preview-generation work needed for the sample corpus.

## Facts
- Copied /tmp/L10_preview.png, /tmp/L10_colorized.dxf, and /tmp/L10_print.png into ~/Desktop/DXF/Samples/DXF; L10_preview.png is 123K.
- Found 702 original DXF files missing a corresponding *_preview.png file.
- 677 of the missing files use SPLINE, LWPOLYLINE, or POLYLINE entities and were classified as spl-support.
- Remaining missing files: 22 INSERT-only, 2 LINE-only, and 1 LINE,TEXT; no read failures were reported.
- Command exited with code 0.

## Concepts
- DXF
- ezdxf
- SPLINE
- LWPOLYLINE
- POLYLINE
- preview generation

## Files
- `/tmp/L10_preview.png`
- `/tmp/L10_colorized.dxf`
- `/tmp/L10_print.png`
- `~/Desktop/DXF/Samples/DXF/L10_preview.png`
- `~/Desktop/DXF/Samples/DXF/L10_colorized.dxf`
- `~/Desktop/DXF/Samples/DXF/L10_print.png`

_Importance: 3 · Confidence: 1_
