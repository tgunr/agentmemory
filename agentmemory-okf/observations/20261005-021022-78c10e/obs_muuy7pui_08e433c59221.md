---
type: FileRead
title: Read ImgTagPlus scanner.py image discovery module
description: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/scanner.py
resource: agentmemory://observation/obs_muuy7pui_08e433c59221
tags: ["file discovery", "image scanning", "pathlib", "Python module", "fileread"]
timestamp: 2026-10-05T07:48:52.504110+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 3
confidence: 1
---
# Summary

Read the scanner.py source file which implements image file discovery for the ImgTagPlus project. The scan() function resolves and validates an input path, then returns a sorted list of absolute Path objects matching recognized image extensions, with optional recursive subdirectory scanning.

## Facts
- Module provides image file discovery by extension for ImgTagPlus
- Supports single-file, directory, and recursive directory scanning via scan()
- IMAGE_EXTENSIONS set: .jpg, .jpeg, .png, .webp, .tiff, .tif, .bmp, .gif (case-insensitive)
- scan(input_path: Path, recursive: bool = False) returns sorted list[Path] of absolute image paths
- Raises FileNotFoundError if path does not exist; ValueError if unrecognized image type or neither file nor directory
- Uses pathlib.Path glob patterns: "**/*" for recursive, "*" for non-recursive

## Concepts
- file discovery
- image scanning
- pathlib
- Python module

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/scanner.py`

_Importance: 3 · Confidence: 1_
