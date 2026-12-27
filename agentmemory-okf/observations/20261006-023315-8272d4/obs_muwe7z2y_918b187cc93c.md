---
type: FileRead
title: Read imgtagplus/scanner.py lines 15-49
description: Image extension definitions and scan() function signature
resource: agentmemory://observation/obs_muwe7z2y_918b187cc93c
tags: ["image file extension filtering", "vector image handling (DXF/SVG/PDF)", "Python pathlib scanning", "fileread"]
timestamp: 2026-10-06T08:04:44.501479+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 4
confidence: 1
---
# Summary

Read the middle section of imgtagplus/scanner.py, revealing the IMAGE_EXTENSIONS constant that bundles raster formats with vector extensions (DXF/SVG/PDF), and the public scan() function that discovers and returns sorted image paths with validation for existence and recognized file types.

## Facts
- File: imgtagplus/scanner.py, 79 total lines, 2595 bytes
- Read lines 15-49 via offset=15, limit=35
- IMAGE_EXTENSIONS set includes .jpg, .jpeg, .png, .webp, .tiff, .tif, .bmp, .gif, and *VECTOR_EXTENSIONS
- DXF/SVG/PDF vector drawings are included via VECTOR_EXTENSIONS and reach pipeline as sibling PNG or on-the-fly render
- scan(input_path: Path, recursive: bool = False) -> list[Path] returns sorted absolute image paths
- scan raises FileNotFoundError for missing path, ValueError for unrecognized image file type

## Concepts
- image file extension filtering
- vector image handling (DXF/SVG/PDF)
- Python pathlib scanning

## Files
- `imgtagplus/scanner.py`

_Importance: 4 · Confidence: 1_
