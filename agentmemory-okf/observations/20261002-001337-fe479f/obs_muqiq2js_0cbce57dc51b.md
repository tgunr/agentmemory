---
type: CommandRun
title: Inspected rasterize_vector function and server operations docs
description: grep on imgtagplus/converter.py and docs/OPERATIONS.md in imgtagplus-fork
resource: agentmemory://observation/obs_muqiq2js_0cbce57dc51b
tags: ["vector rasterization", "context manager temporary file cleanup", "web server health check", "IP rate limiting", "resvg CLI dependency", "commandrun"]
timestamp: 2026-10-02T05:24:10.213686+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

Ran grep to locate the vector rasterization entry point and server operational details. The code shows rasterize_vector validates input, detects format, delegates to SVG or DXF rasterizers, and returns a context-managed RasterHandle that cleans up its temp PNG. The ops doc describes a CLI-managed detached server on port 5000 with a health endpoint, no path sandboxing, single-job concurrency, and IP-based sliding-window rate limiting.

## Facts
- `rasterize_vector` is defined at line 147 of imgtagplus/converter.py, accepts path: Path and target_px: int = DEFAULT_RASTER_PX, returns RasterHandle
- It calls detect_vector_format(path) and dispatches to _rasterize_svg for svg or _rasterize_dxf for other vector formats
- `RasterHandle` (line 164) is a context manager owning a temporary PNG; close() removes the temp dir with shutil.rmtree
- _rasterize_svg requires the `resvg` CLI on PATH and raises UnsupportedVectorError if missing
- docs/OPERATIONS.md: web UI server managed by imgtagplus/cli.py via --start-server, --stop-server, --restart-server
- CLI launches imgtagplus/server.py as a detached subprocess; startup confirmed only when http://127.0.0.1:5000/health returns HTTP 200
- Web UI has no path restrictions; browsing starts at user home and tagging accepts any readable local path
- Server enforces per-client-IP rate limits using a 10-second sliding window; excess returns HTTP 429; limits are in-memory and reset on restart

## Concepts
- vector rasterization
- context manager temporary file cleanup
- web server health check
- IP rate limiting
- resvg CLI dependency

## Files
- `imgtagplus/converter.py`
- `docs/OPERATIONS.md`

_Importance: 5 · Confidence: 1_
