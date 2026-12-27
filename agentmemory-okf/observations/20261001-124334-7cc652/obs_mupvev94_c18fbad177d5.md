---
type: discovery
title: Cairo library discovery: macOS naming mismatch breaks cairocffi
description: Homebrew provides libcairo.2.dylib but cairocffi searches Linux-style names
resource: agentmemory://observation/obs_mupvev94_c18fbad177d5
tags: ["cairo", "cairocffi", "macOS library loading", "Homebrew", "discovery"]
timestamp: 2026-10-01T18:31:36.374386+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

Investigated cairo availability on macOS. The system library is present and loadable directly, but cairocffi cannot locate it because it searches for Linux-style library names (cairo-2, libcairo.so.2) rather than the macOS dylib name. Alternative renderers (resvg, ImageMagick) are available as fallbacks.

## Facts
- libcairo.2.dylib exists at /opt/homebrew/lib/libcairo.2.dylib and loads via ctypes.CDLL with RTLD_GLOBAL
- cairocffi fails with OSError: no library called "cairo-2", "cairo", "libcairo-2", or "libcairo.so.2" found
- resvg, magick, and convert are installed at /opt/homebrew/bin/
- Python environment is /Users/davec/Desktop/DXF/imgtagplus-fork/.venv/bin/python

## Concepts
- cairo
- cairocffi
- macOS library loading
- Homebrew

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/.venv/bin/python`

_Importance: 5 · Confidence: 1_
