---
type: FileRead
title: Image scanner module for ImgTagPlus
description: Reads scanner.py, the image discovery helper for the ImgTagPlus project
resource: agentmemory://observation/obs_mupvpsfe_6d82275f5c9e
tags: ["image file discovery", "pathlib glob", "recursive directory scanning", "extension filtering", "Python", "fileread"]
timestamp: 2026-10-01T18:40:05.925022+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 2
confidence: 1
---
# Summary

The read exposed the core image discovery helper used by ImgTagPlus. It supports both a single image and directory scanning with optional recursion, returning sorted absolute paths and raising clear errors for invalid inputs.

## Facts
- scanner.py is 72 lines and 2250 bytes, defining image file discovery for ImgTagPlus.
- IMAGE_EXTENSIONS contains .jpg, .jpeg, .png, .webp, .tiff, .tif, .bmp, and .gif; matching is case-insensitive via suffix.lower().
- scan(input_path: Path, recursive: bool = False) resolves the path and raises FileNotFoundError if it does not exist.
- It raises ValueError for a non-image file or a path that is neither a file nor a directory.
- A single image file returns a one-element list; a directory uses glob pattern "**/*" when recursive else "*", filters image files, resolves them, and returns sorted absolute paths alphabetically.
- Logging is done with a module logger, recording the single image or the count and recursive/non-recursive scan mode.

## Concepts
- image file discovery
- pathlib glob
- recursive directory scanning
- extension filtering
- Python

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/scanner.py`

_Importance: 2 · Confidence: 1_
