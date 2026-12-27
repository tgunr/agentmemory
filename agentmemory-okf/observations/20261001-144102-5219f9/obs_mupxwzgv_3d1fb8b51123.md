---
type: FileRead
title: Read image scanner module
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/scanner.py
resource: agentmemory://observation/obs_mupxwzgv_3d1fb8b51123
tags: ["file discovery", "image extension filtering", "pathlib glob scanning", "fileread"]
timestamp: 2026-10-01T19:41:40.874395+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 3
confidence: 1
---
# Summary

Read scanner.py, which implements image file discovery for ImgTagPlus. It defines recognized image extensions including vector formats (.svg/.dxf) that get rasterized by app.py before tagging. The scan() function resolves paths, validates existence and file type, then globs directories recursively or non-recursively returning sorted absolute paths.

## Facts
- Module provides image file discovery for ImgTagPlus supporting single-file, directory, and recursive directory scanning
- IMAGE_EXTENSIONS set includes .jpg, .jpeg, .png, .webp, .tiff, .tif, .bmp, .gif, .svg, .dxf
- .svg/.dxf vector formats are discovered here and rasterized on the fly by app.py via converter before tagging
- scan(input_path: Path, recursive: bool = False) -> list[Path] returns sorted absolute paths
- Raises FileNotFoundError if input path does not exist; ValueError for unrecognized image file type
- File is 75 lines, 2411 bytes, not truncated

## Concepts
- file discovery
- image extension filtering
- pathlib glob scanning

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/scanner.py`

_Importance: 3 · Confidence: 1_
