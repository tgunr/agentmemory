---
type: FileRead
title: Read scanner.py (image discovery module)
description: ImgTagPlus image file discovery by extension
resource: agentmemory://observation/obs_mupvvfg1_d194140d0300
tags: ["image file discovery", "Path scanning", "fileread"]
timestamp: 2026-10-01T18:44:29.036519+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 3
confidence: 1
---
# Summary

Read the top of scanner.py, which defines the recognized image extensions and the scan entry point. The function handles missing paths and single-file validation; directory/recursive logic continues beyond the truncated portion.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/scanner.py (72 lines total, first 60 shown)
- IMAGE_EXTENSIONS set includes .jpg, .jpeg, .png, .webp, .tiff, .tif, .bmp, .gif (case-insensitive)
- scan(input_path, recursive=False) returns sorted list of absolute Path objects
- Resolves input_path; raises FileNotFoundError if it does not exist
- Single-file input must have recognized image suffix or raises ValueError
- Directory branch begins at line 60; remainder truncated

## Concepts
- image file discovery
- Path scanning

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/scanner.py`

_Importance: 3 · Confidence: 1_
