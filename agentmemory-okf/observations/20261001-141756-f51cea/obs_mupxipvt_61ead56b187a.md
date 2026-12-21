---
type: task
title: Implement PNG, SVG, and DXF classification support
description: Kanban task t_5054147f in /Users/davec/Desktop/DXF/imgtagplus
resource: agentmemory://observation/obs_mupxipvt_61ead56b187a
tags: ["image classification", "SVG/DXF vector rasterization", "temp file management", "pytest", "kanban task tracking", "task"]
timestamp: 2026-10-01T19:30:35.269248+00:00
source: agentmemory
session_id: 20261001_141756_f51cea
importance: 6
confidence: 1
---
# Summary

Task t_5054147f extends an image classifier to support PNG, SVG, and DXF files. converter.py and scanner.py are complete, handling safe vector format detection, rasterization via resvg CLI and ezdxf/Matplotlib, and isolated temp-file management. Remaining work includes wiring app.py and cli.py, adding tests and fixtures, running pytest, and making a scoped commit excluding cli.py and server.py. The task burned its 150-iteration budget without completing.

## Facts
- Task status: running; iteration budget exhausted (150/150), could not complete within allowed iterations
- converter.py WRITTEN (268 lines): safe format detection (detect_vector_format / is_valid_vector), 100MB size guard, SVG validation (XML root must be <svg>, binary-magic rejection), DXF validation (ASCII SECTION marker or AutoCAD Binary DXF sentinel)
- SVG→PNG via resvg CLI (verified 0.48.1 at /opt/homebrew/bin/resvg; cairosvg/cairocffi rejected — dyld cannot resolve libcairo); DXF→PNG via ezdxf 1.4.4 + MatplotlibBackend
- RasterHandle context manager owns isolated tempfile.mkdtemp() raster with cleanup on exit; typed errors: VectorFormatError / UnsupportedVectorError / ConversionError
- scanner.py PATCHED: IMAGE_EXTENSIONS now includes .svg and .dxf
- Remaining: app.py routing vector files through rasterize_vector() before tagger.tag_image with _tag_with() helper and --no-vector skip path; cli.py --no-vector and --vector-px flags (do NOT commit cli.py or server.py)
- Remaining: tests/test_converter.py + fixtures (real DXFs from /Users/davec/Desktop/DXF/image-classifier/public/samples/{13.dxf,2-line.dxf}, hand-written SVG, invalid cases: PNG bytes renamed .svg, empty file, XML-with-wrong-root)
- Scoped commit: converter.py, scanner.py, app.py, tests/*, requirements-full.txt/pyproject only; exclude cli.py + server.py
- Constraints: taxonomy commit 2f735fc intact; no writes to kanban DB (read-only heredoc pattern only); no cairosvg retries

## Concepts
- image classification
- SVG/DXF vector rasterization
- temp file management
- pytest
- kanban task tracking

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/converter.py`
- `/Users/davec/Desktop/DXF/imgtagplus/scanner.py`
- `/Users/davec/Desktop/DXF/imgtagplus/app.py`
- `/Users/davec/Desktop/DXF/imgtagplus/cli.py`
- `/Users/davec/Desktop/DXF/imgtagplus/tests/test_converter.py`

_Importance: 6 · Confidence: 1_
