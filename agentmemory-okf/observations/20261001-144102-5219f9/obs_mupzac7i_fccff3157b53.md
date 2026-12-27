---
type: FileRead
title: Read scanner.py - image file discovery module
description: ImgTagPlus image discovery: extension-based scanning for single files and directories
resource: agentmemory://observation/obs_mupzac7i_fccff3157b53
tags: ["image file discovery", "pathlib glob scanning", "extension-based filtering", "fileread"]
timestamp: 2026-10-01T20:20:03.528976+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 2
confidence: 1
---
# Summary

Read the scanner module which implements extension-based image discovery for ImgTagPlus. It supports single-file, non-recursive, and recursive directory scanning, and includes vector drawing formats (.svg/.dxf) alongside raster images for later conversion.

## Facts
- Module: imgtagplus/scanner.py (75 lines)
- IMAGE_EXTENSIONS includes jpg, jpeg, png, webp, tiff, tif, bmp, gif, svg, dxf (case-insensitive)
- scan(input_path, recursive=False) returns sorted list of absolute image Paths
- Handles single file (validates extension) and directory (glob * or **/*)
- Raises FileNotFoundError if path missing; ValueError if file not recognised image or path not file/dir
- Vector formats .svg/.dxf discovered here and rasterized later by app.py via converter

## Concepts
- image file discovery
- pathlib glob scanning
- extension-based filtering

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/scanner.py`

_Importance: 2 · Confidence: 1_
