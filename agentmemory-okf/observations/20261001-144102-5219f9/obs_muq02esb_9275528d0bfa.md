---
type: FileRead
title: ImgTagPlus scanner image discovery
description: Read scanner.py for image file discovery logic
resource: agentmemory://observation/obs_muq02esb_9275528d0bfa
tags: ["Python pathlib", "image file discovery", "recursive directory scanning", "file extension filtering", "SVG and DXF rasterization", "fileread"]
timestamp: 2026-10-01T20:41:53.239390+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 2
confidence: 1
---
# Summary

The tool read ImgTagPlus scanner.py, which implements image discovery for single files and directories. It filters by a case-insensitive extension set including SVG and DXF, with recursive and non-recursive directory modes. This matters because vector formats are expected to be rasterized later by app.py before tagging.

## Facts
- scanner.py defines IMAGE_EXTENSIONS with .jpg .jpeg .png .webp .tiff .tif .bmp .gif .svg .dxf and uses case-insensitive suffix matching.
- scan(input_path: Path, recursive: bool = False) returns a sorted list of absolute Path objects for discovered image files.
- It resolves the input path and raises FileNotFoundError if it does not exist, or ValueError if a single file is not a recognized image type or the input is neither file nor directory.
- Directory scanning uses glob pattern **/* when recursive is true and * otherwise, filters to files with recognized suffixes, and logs the found count and scanning mode.
- SVG and DXF are included as image extensions for discovery and are rasterized on the fly by app.py via converter before tagging.

## Concepts
- Python pathlib
- image file discovery
- recursive directory scanning
- file extension filtering
- SVG and DXF rasterization

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/scanner.py`

_Importance: 2 · Confidence: 1_
