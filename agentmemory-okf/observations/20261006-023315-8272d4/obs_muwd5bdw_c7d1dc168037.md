---
type: FileRead
title: Read DXF rendering module
description: imgtagplus/dxf_render.py
resource: agentmemory://observation/obs_muwd5bdw_c7d1dc168037
tags: ["DXF to PNG rasterization", "ezdxf", "matplotlib backend", "content-addressable cache", "vector to raster", "fileread"]
timestamp: 2026-10-06T07:34:40.865747+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 4
confidence: 1
---
# Summary

The module provides a way to rasterize DXF files into PNGs so they can be processed by vision models like CLIP or Florence. It includes robust caching logic based on file content to avoid redundant renders.

## Facts
- Converts DXF vector drawings to PNG via ezdxf and Matplotlib.
- Uses a white background (#ffffff) to ensure dark linework (ACI 250) is visible.
- Implements deterministic caching in ~/.cache/imgtagplus/dxf_renders/ using SHA-256 file content hashes.
- Supports overriding cache directory via IMGTAGPLUS_DXF_CACHE environment variable.
- Target resolution is roughly 1024px on the long edge (150 DPI, 8x8 figure size).

## Concepts
- DXF to PNG rasterization
- ezdxf
- matplotlib backend
- content-addressable cache
- vector to raster

## Files
- `imgtagplus/dxf_render.py`

_Importance: 4 · Confidence: 1_
