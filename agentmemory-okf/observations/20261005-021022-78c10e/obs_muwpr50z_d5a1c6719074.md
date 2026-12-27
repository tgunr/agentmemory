---
type: FileRead
title: Read image scanner module
description: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/scanner.py
resource: agentmemory://observation/obs_muwpr50z_d5a1c6719074
tags: ["image file discovery", "file extension filtering", "recursive directory scanning", "pathlib Path.glob", "fileread"]
timestamp: 2026-10-06T13:27:34.448873+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 3
confidence: 1
---
# Summary

Read the ImgTagPlus scanner module that handles image file discovery by extension. It supports single-file, directory, and recursive directory scanning with case-insensitive extension matching, and includes vector formats that are rasterized later by app.py.

## Facts
- File defines IMAGE_EXTENSIONS set including raster formats (.jpg, .jpeg, .png, .webp, .tiff, .tif, .bmp, .gif) and vector formats (.svg, .dxf)
- scan() function accepts input_path (Path) and recursive (bool=False), returns sorted list[Path] of absolute image paths
- Raises FileNotFoundError if input_path does not exist; ValueError if single file is not a recognised image type
- Uses input_path.glob("**/*") for recursive mode or "*" for non-recursive, filtering by p.is_file() and suffix in IMAGE_EXTENSIONS
- Vector formats (.svg/.dxf) are discovered here and rasterized on the fly by app.py via converter before tagging
- Total lines: 75, file size: 2411 bytes, not truncated

## Concepts
- image file discovery
- file extension filtering
- recursive directory scanning
- pathlib Path.glob

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/scanner.py`

_Importance: 3 · Confidence: 1_
