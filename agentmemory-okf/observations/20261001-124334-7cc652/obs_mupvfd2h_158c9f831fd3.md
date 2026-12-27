---
type: CommandRun
title: Probe resvg/PIL/pymupdf availability
description: Environment capability check for SVG/PDF rendering stack
resource: agentmemory://observation/obs_mupvfd2h_158c9f831fd3
tags: ["SVG rendering", "PIL", "resvg", "pymupdf", "commandrun"]
timestamp: 2026-10-01T18:31:59.461437+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 4
confidence: 1
---
# Summary

Ran /tmp/probe_resvg.py to check the rendering toolchain. PIL and resvg (0.48.1) are installed and usable for SVG rasterization; pymupdf is not installed, so PDF rendering via that library is unavailable.

## Facts
- PIL available, version 12.3.0
- resvg available, version 0.48.1, CLI SVG-to-PNG renderer with --width/-w, -c stdout, stdin support
- pymupdf absent: ModuleNotFoundError
- Probe script exited 0 (missing module handled gracefully)

## Concepts
- SVG rendering
- PIL
- resvg
- pymupdf

## Files
- `/tmp/probe_resvg.py`

_Importance: 4 · Confidence: 1_
