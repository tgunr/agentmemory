---
type: FileRead
title: Read scanner.py — image discovery module for ImgTagPlus
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/scanner.py
resource: agentmemory://observation/obs_mupudiwk_331e043b67dc
tags: ["image file discovery", "file extension filtering", "recursive directory scanning", "pathlib glob", "fileread"]
timestamp: 2026-10-01T18:02:34.098951+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 3
confidence: 1
---
# Summary

Read the scanner module responsible for discovering image files in ImgTagPlus. It resolves paths, validates existence and type, filters by known image extensions, and returns sorted absolute Paths with logging at each stage. This is core input-handling logic for the image tagging tool.

## Facts
- File is 72 lines, 2250 bytes; defines IMAGE_EXTENSIONS set {.jpg, .jpeg, .png, .webp, .tiff, .tif, .bmp, .gif}
- scan(input_path: Path, recursive: bool = False) returns sorted list[Path] of discovered images, case-insensitive suffix matching
- Supports single-file input (validates extension), non-recursive directory glob "*", and recursive glob "**/*"
- Raises FileNotFoundError if path missing; ValueError if file is not an image or path is neither file nor directory

## Concepts
- image file discovery
- file extension filtering
- recursive directory scanning
- pathlib glob

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/scanner.py`

_Importance: 3 · Confidence: 1_
