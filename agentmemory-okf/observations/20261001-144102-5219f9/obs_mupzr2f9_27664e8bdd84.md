---
type: FileRead
title: Read ImgTagPlus scanner and app source
description: Inspected imgtagplus/scanner.py and first 130 lines of imgtagplus/app.py
resource: agentmemory://observation/obs_mupzr2f9_27664e8bdd84
tags: ["image file discovery", "extension-based scanning", "recursive directory globbing", "vector rasterization", "Python pathlib", "fileread"]
timestamp: 2026-10-01T20:33:04.001411+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 3
confidence: 1
---
# Summary

The agent read the discovery logic and application entrypoint to understand how ImgTagPlus locates image files and handles vector formats. This establishes that SVG and DXF files are included in image scanning but require rasterization before tagging.

## Facts
- scanner.py defines IMAGE_EXTENSIONS including .jpg, .jpeg, .png, .webp, .tiff, .tif, .bmp, .gif, .svg, and .dxf.
- scan(input_path, recursive=False) resolves the path, raises FileNotFoundError if missing, raises ValueError for non-image files or invalid input type, and returns sorted absolute Path objects.
- Directory scanning uses glob pattern '**/*' when recursive=True, otherwise '*', filtering by image extension.
- Vector formats .svg and .dxf are included in image discovery and are rasterized on the fly by app.py via the converter before tagging.
- app.py is the main orchestrator with a run() function that ties together scanning, tagging, metadata writing, monitoring, and error handling; it imports converter constants DEFAULT_RASTER_PX and VECTOR_EXTENSIONS plus converter errors.

## Concepts
- image file discovery
- extension-based scanning
- recursive directory globbing
- vector rasterization
- Python pathlib

## Files
- `imgtagplus/scanner.py`
- `imgtagplus/app.py`

_Importance: 3 · Confidence: 1_
