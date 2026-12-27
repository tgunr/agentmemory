---
type: FileRead
title: SVG/DXF rasterization logic in converter.py
description: Inspected imgtagplus/converter.py lines 180-270 and checked available conversion tools
resource: agentmemory://observation/obs_muqj4uy4_1ead3c7e5e18
tags: ["SVG rasterization", "DXF rendering", "resvg CLI", "ezdxf matplotlib backend", "image conversion pipeline", "fileread"]
timestamp: 2026-10-02T05:35:40.201511+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

Read the SVG and DXF rasterization functions in imgtagplus/converter.py to understand the vector-to-png conversion pipeline. SVG uses the resvg CLI; DXF uses ezdxf with matplotlib. Confirmed resvg is available on PATH. Also listed sample PNG/SVG assets in the project tree.

## Facts
- resvg is installed at /opt/homebrew/bin/resvg; rsvg-convert and inkscape were not found
- _rasterize_svg() calls resvg CLI with --quiet, --width=N, --background=white, writes to a temp PNG, raises ConversionError on failure or timeout (RESVG_TIMEOUT_S)
- _rasterize_dxf() uses ezdxf + matplotlib Agg backend to render DXF modelspace to PNG at 100 DPI, figure sized to target_px inches
- Both functions return RasterHandle(tmpdir, out, path, format_tag) with format "svg" or "dxf"
- Temporary directories use tempfile.mkdtemp with prefixes imgtagplus-svg- and imgtagplus-dxf-
- PNG/SVG assets exist under /Users/davec/Desktop/DXF/QuickLook/build and image-classifier/

## Concepts
- SVG rasterization
- DXF rendering
- resvg CLI
- ezdxf matplotlib backend
- image conversion pipeline

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/converter.py`

_Importance: 5 · Confidence: 1_
