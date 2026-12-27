---
type: FileRead
title: Read imgtagplus scanner.py image discovery module
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/scanner.py
resource: agentmemory://observation/obs_mupv176u_ce8492f374cf
tags: ["image file discovery", "directory scanning", "pathlib.Path", "file extension filtering", "fileread"]
timestamp: 2026-10-01T18:20:58.659693+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 3
confidence: 1
---
# Summary

Read the scanner.py module which implements image file discovery for ImgTagPlus. It defines supported image extensions and a scan() function that resolves input paths, validates existence and type, then returns sorted absolute Path objects for discovered images, with optional recursive directory traversal.

## Facts
- File contains image file discovery logic for ImgTagPlus project
- IMAGE_EXTENSIONS set includes .jpg, .jpeg, .png, .webp, .tiff, .tif, .bmp, .gif (case-insensitive)
- scan() function accepts input_path (Path) and recursive (bool=False), returns sorted list[Path]
- Supports single-file validation, non-recursive directory glob, and recursive directory glob (**/*)
- Raises FileNotFoundError for missing paths and ValueError for unrecognized image files or non-file/non-dir paths
- File size 2250 bytes, 72 lines, not truncated

## Concepts
- image file discovery
- directory scanning
- pathlib.Path
- file extension filtering

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/scanner.py`

_Importance: 3 · Confidence: 1_
