---
type: discovery
title: IMAGE_EXTENSIONS set includes SVG and DXF, validated in server.py
description: Inspected imgtagplus/scanner.py, server.py, and app.py to understand image type handling
resource: agentmemory://observation/obs_muqj7ser_132257b87ddd
tags: ["IMAGE_EXTENSIONS", "image file extension validation", "DXF SVG rasterization on the fly", "XMP metadata writing", "discovery"]
timestamp: 2026-10-02T05:37:56.879087+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

Ran sed/grep commands to inspect how imgtagplus discovers and validates image files. Confirmed that IMAGE_EXTENSIONS lives in scanner.py and includes raster plus vector formats (SVG, DXF), with server.py enforcing the set via a 400 error for unsupported suffixes, while app.py performs XMP writing after tagging.

## Facts
- IMAGE_EXTENSIONS: set[str] is defined in imgtagplus/scanner.py and includes .jpg, .jpeg, .png, .webp, .tiff, .tif, .bmp, .gif, .svg, .dxf
- Vector formats .svg/.dxf are noted as being rasterized on the fly by app.py via converter before tagging
- imgtagplus/server.py imports IMAGE_EXTENSIONS and scan from imgtagplus.scanner
- server.py line 317-318 validates resolved_path.suffix.lower() against IMAGE_EXTENSIONS, raising HTTPException 400 "Unsupported image type" for mismatches
- app.py around lines 300-320 handles writing XMP tags (write_xmp) and logging tag results during batch processing

## Concepts
- IMAGE_EXTENSIONS
- image file extension validation
- DXF SVG rasterization on the fly
- XMP metadata writing

## Files
- `imgtagplus/scanner.py`
- `imgtagplus/server.py`
- `imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
