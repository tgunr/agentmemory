---
type: FileRead
title: Read imgtagplus scanner.py image discovery module
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/scanner.py
resource: agentmemory://observation/obs_muptpu5q_03902ebb7fbd
tags: ["image file discovery", "pathlib.Path", "file extension filtering", "recursive directory scanning", "fileread"]
timestamp: 2026-10-01T17:44:08.938159+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 3
confidence: 1
---
# Summary

Read the scanner.py module from the imgtagplus package, which implements image file discovery by extension. It provides a scan function that accepts a single image file or directory, optionally recurses into subdirectories, validates extensions case-insensitively, logs results, and returns alphabetically sorted absolute Path objects.

## Facts
- Defines IMAGE_EXTENSIONS set: .jpg, .jpeg, .png, .webp, .tiff, .tif, .bmp, .gif
- scan(input_path: Path, recursive: bool = False) returns sorted list[Path] of absolute image paths
- Supports single-file, directory, and recursive directory scanning via glob patterns "**/*" and "*"
- Raises FileNotFoundError if input path does not exist; ValueError if file is not a recognized image type
- File is 72 lines, 2250 bytes, not truncated

## Concepts
- image file discovery
- pathlib.Path
- file extension filtering
- recursive directory scanning

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/scanner.py`

_Importance: 3 · Confidence: 1_
