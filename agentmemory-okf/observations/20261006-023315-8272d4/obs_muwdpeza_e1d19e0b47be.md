---
type: FileRead
title: Read vector_render.py
description: Examining vector-to-PNG conversion logic
resource: agentmemory://observation/obs_muwdpeza_e1d19e0b47be
tags: ["vector to raster conversion", "sibling file pattern", "mtime validation", "DXF/SVG/PDF rendering", "fileread"]
timestamp: 2026-10-06T07:50:18.643674+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 4
confidence: 1
---
# Summary

I read the implementation of imgtagplus/vector_render.py to understand how vector files are handled. The system uses a "sibling PNG" approach where a PNG version of a vector file is stored in the same directory to avoid re-rendering unless the source changes.

## Facts
- The module converts DXF, SVG, and PDF files into sibling PNG files for compatibility with PIL/CLIP.
- Conversion is triggered if a sibling PNG is missing or if the source file's mtime is newer than the PNG's.
- Supported extensions: .dxf, .svg, .pdf.
- Render settings: 150 DPI, 8x8 figure size, white background (#ffffff).

## Concepts
- vector to raster conversion
- sibling file pattern
- mtime validation
- DXF/SVG/PDF rendering

## Files
- `imgtagplus/vector_render.py`

_Importance: 4 · Confidence: 1_
