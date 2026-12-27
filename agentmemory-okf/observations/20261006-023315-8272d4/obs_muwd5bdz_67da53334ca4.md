---
type: FileRead
title: Image file discovery and scanning for ImgTagPlus
description: Read of imgtagplus/scanner.py
resource: agentmemory://observation/obs_muwd5bdz_67da53334ca4
tags: ["Python pathlib", "image file discovery", "recursive globbing", "case-insensitive extension filtering", "DXF rasterization", "fileread"]
timestamp: 2026-10-06T07:34:40.866529+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 3
confidence: 1
---
# Summary

Read imgtagplus/scanner.py to understand how ImgTagPlus discovers image files. The module exposes IMAGE_EXTENSIONS and a scan function that handles single files and directories with optional recursive globbing. Results are absolute sorted Path objects, and DXF inputs are included because they are rasterized to PNG before tagging and preview.

## Facts
- The module defines IMAGE_EXTENSIONS with .jpg, .jpeg, .png, .webp, .tiff, .tif, .bmp, .gif and DXF_EXTENSIONS imported from imgtagplus.dxf_render.
- DXF vector drawings are included in image discovery and are rasterized to PNG via imgtagplus.dxf_render before tagging or preview.
- scan(input_path, recursive=False) resolves the input path and raises FileNotFoundError if it does not exist.
- For a single file, it checks the lowercased suffix against IMAGE_EXTENSIONS and raises ValueError for non-image files; valid files return a one-element list.
- For a directory, it uses glob pattern **/* when recursive is true and * otherwise, filters files whose lowercased suffix is in IMAGE_EXTENSIONS, and returns absolute paths sorted alphabetically.
- A path that is neither file nor directory raises ValueError.

## Concepts
- Python pathlib
- image file discovery
- recursive globbing
- case-insensitive extension filtering
- DXF rasterization

## Files
- `imgtagplus/scanner.py`

_Importance: 3 · Confidence: 1_
