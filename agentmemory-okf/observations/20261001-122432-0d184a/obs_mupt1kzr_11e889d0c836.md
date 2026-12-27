---
type: Search
title: Found image extensions and tags in imgtagplus Python files
description: Searched *.py for image-related patterns in /Users/davec/Desktop/DXF/imgtagplus/imgtagplus
resource: agentmemory://observation/obs_mupt1kzr_11e889d0c836
tags: ["image file extensions", "image tagging vocabulary", "DXF", "search"]
timestamp: 2026-10-01T17:25:17.314078+00:00
source: agentmemory
session_id: 20261001_122432_0d184a
importance: 3
confidence: 1
---
# Summary

A file search for image-related patterns in the imgtagplus package found IMAGE_EXTENSIONS defined in scanner.py and a list of object tags in tags.py. This reveals the supported image formats and tag vocabulary used by the image tagging system.

## Facts
- scanner.py lines 15-18 define IMAGE_EXTENSIONS: set[str] = {".jpg", ".jpeg", ".png", ".webp", ".tiff", ".tif", ".bmp", ".gif"}
- tags.py lines 43-45 contain object tag vocabulary including "painting", "sculpture", "statue", "fountain", "mural", "gift", "box", "basket", "vase", "jar", "barrel", "key", "lock", "chain", "rope", "wire", "cable"
- Search pattern matched (PNG|SVG|DXF|dxf|svg|png|jpg|jpeg|webp|gif) returned 7 total matches across 2 files

## Concepts
- image file extensions
- image tagging vocabulary
- DXF

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/scanner.py`
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/tags.py`

_Importance: 3 · Confidence: 1_
