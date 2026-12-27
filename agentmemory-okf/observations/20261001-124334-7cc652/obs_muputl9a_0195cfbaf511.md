---
type: FileRead
title: Read scanner.py image discovery module
description: imgtagplus image file scanning logic
resource: agentmemory://observation/obs_muputl9a_0195cfbaf511
tags: ["file discovery", "image scanning", "pathlib", "Python module", "fileread"]
timestamp: 2026-10-01T18:15:03.643710+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 3
confidence: 1
---
# Summary

Read the scanner.py module from the imgtagplus-fork project. It implements image file discovery using pathlib, filtering by case-insensitive extension matching and returning sorted absolute paths. The module logs discovery results and validates input existence and type before scanning.

## Facts
- File defines IMAGE_EXTENSIONS set: .jpg, .jpeg, .png, .webp, .tiff, .tif, .bmp, .gif
- scan() function accepts Path input_path and bool recursive, returns sorted list[Path] of absolute paths
- Supports single-file, non-recursive directory, and recursive directory scanning modes
- Raises FileNotFoundError if input_path does not exist; ValueError for non-image files or paths that are neither file nor directory
- File is 72 lines, 2250 bytes, not truncated

## Concepts
- file discovery
- image scanning
- pathlib
- Python module

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/scanner.py`

_Importance: 3 · Confidence: 1_
