---
type: file_write
title: Created AGENTS.md agent context file
description: Project guide for ImgTagPlus local-first image tagger
resource: agentmemory://observation/obs_muweblk4_c003166b6500
tags: ["agent context", "repository file map", "local-first image tagging", "vector rasterization pipeline", "XMP sidecars", "file_write"]
timestamp: 2026-10-06T08:07:33.599012+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 7
confidence: 1
---
# Summary

Created a structured agent context document for the ImgTagPlus repository, summarizing module responsibilities, verification commands, conventions, and repository state. This gives future agent sessions a concise map of the codebase and operational expectations without rediscovering files.

## Facts
- Wrote 2973 bytes to /Users/davec/Desktop/DXF/imgtagplus-fork/AGENTS.md
- Document maps core modules: cli.py, app.py, scanner.py, converter.py, tagger.py, vlm.py, tags.py, metadata.py, server.py, tui.py, logger.py, monitor.py, profiler.py
- Supported image extensions include raster (jpg/jpeg/png/webp/tiff/tif/bmp/gif) and vector (svg/dxf)
- Vector conversion uses resvg CLI for SVG and ezdxf + matplotlib Agg for DXF, with temporary raster handles cleaned on exit
- Verification commands specified: pytest converter/scanner, full pytest, and import smoke test
- Conventions include sidecar naming, vector temp dir prefixes, malformed-file handling, git remotes, and edit-without-commit guidance

## Concepts
- agent context
- repository file map
- local-first image tagging
- vector rasterization pipeline
- XMP sidecars

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/AGENTS.md`

_Importance: 7 · Confidence: 1_
