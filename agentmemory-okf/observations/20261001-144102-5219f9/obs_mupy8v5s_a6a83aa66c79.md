---
type: FileRead
title: Read scanner.py image discovery logic
description: ImgTagPlus scanner.py defines image file discovery behavior
resource: agentmemory://observation/obs_mupy8v5s_a6a83aa66c79
tags: ["image file discovery", "recursive directory scanning", "file extension filtering", "SVG DXF rasterization", "pathlib glob patterns", "fileread"]
timestamp: 2026-10-01T19:50:55.165002+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 2
confidence: 1
---
# Summary

The read shows scanner.py centralizes image file discovery for ImgTagPlus. It handles explicit single files and directory scans with optional recursion, applying extension filtering and sorting. SVG/DXF inclusion relies on downstream rasterization in app.py.

## Facts
- scanner.py implements image file discovery for ImgTagPlus, supporting single files, directories, and recursive directory scans.
- IMAGE_EXTENSIONS contains .jpg, .jpeg, .png, .webp, .tiff, .tif, .bmp, .gif, .svg, and .dxf; suffix matching is case-insensitive.
- scan(input_path, recursive=False) resolves the input path and raises FileNotFoundError if it does not exist.
- For a single file, scan returns a one-item list when the suffix is recognized, otherwise raises ValueError for an unrecognized image type.
- For a directory, scan uses glob pattern "*" when recursive is false and "**/*" when true, filters files by recognized suffix, resolves paths, and returns them sorted alphabetically.
- SVG and DXF are included because app.py rasterizes them via converter before tagging.

## Concepts
- image file discovery
- recursive directory scanning
- file extension filtering
- SVG DXF rasterization
- pathlib glob patterns

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/scanner.py`

_Importance: 2 · Confidence: 1_
