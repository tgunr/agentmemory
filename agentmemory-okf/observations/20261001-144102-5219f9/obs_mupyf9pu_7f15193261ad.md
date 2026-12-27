---
type: FileRead
title: Read scanner.py image discovery module
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/scanner.py
resource: agentmemory://observation/obs_mupyf9pu_7f15193261ad
tags: ["image file discovery", "Python pathlib scanning", "file extension filtering", "fileread"]
timestamp: 2026-10-01T19:55:53.968522+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 3
confidence: 1
---
# Summary

Read the scanner.py module from the ImgTagPlus fork, which implements image file discovery by extension. It provides a scan() function that resolves a single image file or directory (optionally recursively), filters by IMAGE_EXTENSIONS case-insensitively, and returns sorted absolute Path objects. Vector formats (.svg/.dxf) are included for discovery and rasterized later in the pipeline.

## Facts
- File defines IMAGE_EXTENSIONS set: .jpg, .jpeg, .png, .webp, .tiff, .tif, .bmp, .gif, .svg, .dxf
- scan() function takes Path input and optional recursive bool, returns sorted list[Path] of absolute paths
- Supports single-file, directory, and recursive directory scanning via pathlib glob
- Raises FileNotFoundError if input path does not exist; ValueError for unrecognised file types or non-file/non-dir paths
- .svg/.dxf vector formats are discovered here but rasterized on the fly by app.py via converter before tagging
- File is 75 lines, 2411 bytes, not truncated

## Concepts
- image file discovery
- Python pathlib scanning
- file extension filtering

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/scanner.py`

_Importance: 3 · Confidence: 1_
