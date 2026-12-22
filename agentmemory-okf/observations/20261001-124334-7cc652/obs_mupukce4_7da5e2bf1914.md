---
type: FileRead
title: Read ImgTagPlus scanner.py image discovery module
description: Image file discovery for ImgTagPlus, supporting single-file, directory, and recursive scans
resource: agentmemory://observation/obs_mupukce4_7da5e2bf1914
tags: ["Python file discovery", "pathlib.Path", "recursive glob scanning", "image extension filtering", "fileread"]
timestamp: 2026-10-01T18:07:52.248624+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 2
confidence: 1
---
# Summary

The tool read scanner.py, the image discovery component of the ImgTagPlus fork. This module handles locating image files by extension and is central to how the application determines input files for processing.

## Facts
- Module defines IMAGE_EXTENSIONS as a case-insensitive set: .jpg, .jpeg, .png, .webp, .tiff, .tif, .bmp, .gif
- Function scan(input_path: Path, recursive: bool = False) resolves the input path and returns a sorted list of absolute image paths
- If input_path is a file with a non-image extension, scan raises ValueError; if it does not exist, it raises FileNotFoundError
- Directory scanning uses glob pattern "*" for non-recursive and "**/*" for recursive, filtering files by suffix in IMAGE_EXTENSIONS
- Module uses logging.getLogger(__name__) and logs single-file and scan results with counts

## Concepts
- Python file discovery
- pathlib.Path
- recursive glob scanning
- image extension filtering

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/scanner.py`

_Importance: 2 · Confidence: 1_
