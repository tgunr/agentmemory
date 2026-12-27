---
type: FileRead
title: Image scanner module read
description: imgtagplus/scanner.py - image file discovery
resource: agentmemory://observation/obs_mupwbj57_720ef407be05
tags: ["image file discovery", "Path globbing", "file extension filtering", "fileread"]
timestamp: 2026-10-01T18:57:00.327657+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 3
confidence: 1
---
# Summary

Read the scanner.py module from the imgtagplus-fork project. The module provides image file discovery functionality, recognizing eight image extensions case-insensitively. The scan() function resolves paths, validates existence, handles single files and directories with optional recursive globbing, and returns alphabetically sorted absolute paths.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/scanner.py
- Module defines IMAGE_EXTENSIONS set: .jpg, .jpeg, .png, .webp, .tiff, .tif, .bmp, .gif (case-insensitive)
- scan(input_path: Path, recursive: bool = False) -> list[Path] returns sorted absolute image paths
- Supports single-file, directory, and recursive directory scanning via glob pattern **/* or *
- Raises FileNotFoundError if path does not exist; ValueError if file is not a recognized image type or is neither file nor directory
- File is 72 lines, 2250 bytes, not truncated

## Concepts
- image file discovery
- Path globbing
- file extension filtering

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/scanner.py`

_Importance: 3 · Confidence: 1_
