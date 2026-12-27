---
type: FileRead
title: ImgTagPlus image scanner implementation
description: Reads scanner.py to understand image discovery and file filtering behavior.
resource: agentmemory://observation/obs_muqlyfqp_77f73d71ca71
tags: ["ImgTagPlus", "image file discovery", "Python pathlib", "file extension filtering", "recursive directory traversal", "vector rasterization", "fileread"]
timestamp: 2026-10-02T06:54:39.403606+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 2
confidence: 1
---
# Summary

The file defines the core image discovery logic for ImgTagPlus, including extension handling and recursive directory traversal. It matters because downstream tagging depends on this function returning the correct absolute image paths, with SVG and DXF requiring rasterization by app.py before processing.

## Facts
- scanner.py is part of ImgTagPlus and provides image file discovery for single files, directories, and recursive directory scanning.
- IMAGE_EXTENSIONS includes .jpg, .jpeg, .png, .webp, .tiff, .tif, .bmp, .gif, .svg, and .dxf, with case-insensitive suffix matching.
- SVG and DXF are treated as image inputs for discovery but are rasterized on the fly by app.py via a converter before tagging.
- scan(input_path, recursive=False) resolves the path, returns absolute sorted Path objects, and raises FileNotFoundError if the input does not exist.
- It raises ValueError when a single file has an unrecognized suffix or when the input is neither a file nor a directory.
- Directory scanning uses glob pattern **/* when recursive is True and * otherwise, filters to files whose lowercase suffix is in IMAGE_EXTENSIONS, and logs the count and scan mode.

## Concepts
- ImgTagPlus
- image file discovery
- Python pathlib
- file extension filtering
- recursive directory traversal
- vector rasterization

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/scanner.py`

_Importance: 2 · Confidence: 1_
