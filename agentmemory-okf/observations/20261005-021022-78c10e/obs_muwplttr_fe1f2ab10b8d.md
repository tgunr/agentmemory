---
type: CommandRun
title: RasterHandle lifecycle and resvg dependency checked
description: Grep of imgtagplus/converter.py showed temporary raster handling and SVG conversion requirements.
resource: agentmemory://observation/obs_muwplttr_fe1f2ab10b8d
tags: ["Python context managers", "temporary file cleanup", "SVG rasterization", "resvg CLI dependency", "UnsupportedVectorError", "commandrun"]
timestamp: 2026-10-06T13:23:26.652226+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 3
confidence: 1
---
# Summary

The terminal grep confirmed how temporary raster files are managed and that SVG rasterization depends on the external resvg CLI. This matters for understanding converter behavior, cleanup guarantees, and required runtime dependencies.

## Facts
- RasterHandle is defined at line 164 in imgtagplus/converter.py and owns a temporary PNG rasterized from a vector source.
- Its __init__ stores tmpdir, path, source, and fmt; __enter__ returns self, __exit__ calls close, and close runs shutil.rmtree(self._tmpdir, ignore_errors=True).
- _rasterize_svg(path, target_px) checks for the resvg executable with shutil.which and raises UnsupportedVectorError when missing, with a message saying SVG conversion needs the 'resvg' CLI on PATH (brew install resvg).
- The command exited successfully with exit_code 0.

## Concepts
- Python context managers
- temporary file cleanup
- SVG rasterization
- resvg CLI dependency
- UnsupportedVectorError

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/converter.py`

_Importance: 3 · Confidence: 1_
