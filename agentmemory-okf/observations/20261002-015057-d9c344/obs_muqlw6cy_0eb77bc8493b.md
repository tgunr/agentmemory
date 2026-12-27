---
type: FileRead
title: Read imgtagplus scanner.py image discovery module
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/scanner.py
resource: agentmemory://observation/obs_muqlw6cy_0eb77bc8493b
tags: ["image file discovery", "file extension filtering", "recursive directory scanning", "pathlib", "fileread"]
timestamp: 2026-10-02T06:52:53.932640+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 3
confidence: 1
---
# Summary

Read the scanner.py module responsible for discovering image files in the ImgTagPlus project. The scan() function handles single files and directories (optionally recursively), filters by IMAGE_EXTENSIONS, and returns sorted absolute Path objects. SVG and DXF are included as discoverable formats even though they require rasterization later by app.py.

## Facts
- Defines IMAGE_EXTENSIONS set: .jpg, .jpeg, .png, .webp, .tiff, .tif, .bmp, .gif, .svg, .dxf
- scan(input_path: Path, recursive: bool = False) returns sorted list[Path] of absolute image paths
- Supports single-file, non-recursive directory, and recursive directory scanning via glob pattern
- Raises FileNotFoundError if input_path does not exist; ValueError if file is not a recognized image type
- .svg/.dxf are discovered here but rasterized on the fly by app.py via converter before tagging
- Uses pathlib.Path.resolve() and logging; case-insensitive extension matching via suffix.lower()

## Concepts
- image file discovery
- file extension filtering
- recursive directory scanning
- pathlib

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/scanner.py`

_Importance: 3 · Confidence: 1_
