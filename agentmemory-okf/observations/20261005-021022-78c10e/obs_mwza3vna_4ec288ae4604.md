---
type: FileRead
title: Read server.py image API endpoints
description: imgtagplus FastAPI server lines 328-400
resource: agentmemory://observation/obs_mwza3vna_4ec288ae4604
tags: ["FastAPI", "rate limiting", "image file serving", "vector rasterization SVG DXF", "API pagination", "fileread"]
timestamp: 2026-11-27T17:52:18.166987+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

The agent read a portion of the FastAPI server.py file covering the image listing and single-image serving endpoints, plus the beginning of the tag API. The code enforces rate limiting, path validation, pagination bounds, and on-the-fly rasterization of vector formats (SVG/DXF) to PNG so browsers can display them. This matters for understanding how the DXF image viewer serves and previews files.

## Facts
- File read: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py via read_file tool
- Image listing endpoint enforces rate limit of 100, requires directory path, paginates with safe_limit capped at 120
- /api/image endpoint serves single images with rate limit 200, validates file existence and supported image extensions
- Vector drawings (SVG/DXF) are rasterized to PNG on the fly using imgtagplus.converter.rasterize_vector with cyan-on-dark preview theme
- Taxonomy/editable-tag API section begins at line 394 with _require_image_file helper function

## Concepts
- FastAPI
- rate limiting
- image file serving
- vector rasterization SVG DXF
- API pagination

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py`

_Importance: 4 · Confidence: 1_
