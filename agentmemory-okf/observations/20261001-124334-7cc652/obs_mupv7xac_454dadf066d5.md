---
type: FileRead
title: Read imgtagplus/scanner.py image discovery module
description: Module providing IMAGE_EXTENSIONS set and scan() for file/directory image discovery
resource: agentmemory://observation/obs_mupv7xac_454dadf066d5
tags: ["image file discovery", "pathlib glob", "extension filtering", "fileread"]
timestamp: 2026-10-01T18:26:12.418124+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 3
confidence: 1
---
# Summary

Read the scanner module implementing image discovery: extension-based filtering, single-file validation, non-recursive/recursive directory scanning, sorted absolute paths, and FileNotFoundError/ValueError handling.

## Facts
- Defines IMAGE_EXTENSIONS: {".jpg", ".jpeg", ".png", ".webp", ".tiff", ".tif", ".bmp", ".gif"} (case-insensitive)
- scan(input_path, recursive=False) resolves input_path and raises FileNotFoundError if missing
- Single file input validates suffix against IMAGE_EXTENSIONS else raises ValueError
- Directory input globs "*" or "**/*" (recursive), filters files by extension, returns sorted absolute Path list
- Raises ValueError if path exists but is neither file nor directory

## Concepts
- image file discovery
- pathlib glob
- extension filtering

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/scanner.py`

_Importance: 3 · Confidence: 1_
