---
type: file_edit
title: Add SVG/DXF vector-handling tests to test_app_runtime.py
description: Patched tests for rasterization, --no-vector skip, and invalid vector error handling
resource: agentmemory://observation/obs_mupxdn8o_d9a1974bab26
tags: ["SVG rasterization", "DXF vector handling", "XMP sidecar", "resvg CLI", "pytest mocking with @patch", "vector conversion flags", "file_edit"]
timestamp: 2026-10-01T19:26:38.565235+00:00
source: agentmemory
session_id: 20261001_141756_f51cea
importance: 6
confidence: 1
---
# Summary

Added runtime tests covering the new SVG/DXF vector pipeline: rasterizing vectors via resvg, writing XMP sidecars against the original vector stem, respecting the --no-vector flag, and gracefully erroring on malformed vector files. This validates vector-conversion flags (no_vector, vector_px) and temp-directory cleanup in imgtagplus.app.run.

## Facts
- File patched: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_app_runtime.py (137 lines added at line 188)
- Added MINIMAL_SVG constant and _add_svg(path) helper
- Added _make_vector_args(tmp_path, **overrides) setting args.no_vector=False and args.vector_px=512
- Added _mock_monitor helper
- test_run_tags_svg_via_rasterization: skips if resvg CLI missing; asserts SVG rasterized to .png temp file before tagging, XMP sidecar written to original drawing.xmp, and temp dirs (imgtagplus-svg-*) cleaned up
- test_run_no_vector_skips_svg: with no_vector=True, Tagger.tag_image not called and no .xmp sidecar created
- test_run_invalid_vector_counts_as_error: malformed SVG (PNG header bytes) should exit code 2 instead of crashing
- Tests patch imgtagplus.app.Monitor and imgtagplus.app.scan

## Concepts
- SVG rasterization
- DXF vector handling
- XMP sidecar
- resvg CLI
- pytest mocking with @patch
- vector conversion flags

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_app_runtime.py`

_Importance: 6 · Confidence: 1_
