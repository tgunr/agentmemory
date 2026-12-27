---
type: FileRead
title: Read image scanner module for ImgTagPlus
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/scanner.py
resource: agentmemory://observation/obs_muq0i7sj_79e641a26d8c
tags: ["file discovery", "image extension filtering", "recursive directory scanning", "fileread"]
timestamp: 2026-10-01T20:54:10.667776+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 2
confidence: 1
---
# Summary

Read the scanner.py module which implements image file discovery for ImgTagPlus. It filters files by case-insensitive extension matching and supports single-file, directory, and recursive directory scanning with sorted output. The module also recognizes vector drawing formats (.svg/.dxf) that are rasterized later by app.py during tagging.

## Facts
- File defines IMAGE_EXTENSIONS set including .jpg, .jpeg, .png, .webp, .tiff, .tif, .bmp, .gif, .svg, .dxf
- scan(input_path, recursive=False) returns a sorted list of absolute image Path objects
- Supports single-file, non-recursive directory, and recursive directory scanning modes
- Raises FileNotFoundError for missing paths and ValueError for unrecognized file types
- Vector formats .svg/.dxf are discovered here and rasterized on the fly by app.py via converter before tagging
- File is 75 lines, 2411 bytes, not truncated

## Concepts
- file discovery
- image extension filtering
- recursive directory scanning

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/scanner.py`

_Importance: 2 · Confidence: 1_
