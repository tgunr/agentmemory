---
type: CommandRun
title: Inspect imgtagplus-fork test suite structure
description: Grep across six pytest modules in /Users/davec/Desktop/DXF/imgtagplus-fork
resource: agentmemory://observation/obs_mupzr03j_6319de85f893
tags: ["pytest", "Python", "XMP metadata sidecars", "SVG/DXF rasterization", "image scanning", "embedding disk cache", "unittest mock and patch", "commandrun"]
timestamp: 2026-10-01T20:33:00.987079+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 3
confidence: 1
---
# Summary

A grep pass mapped the pytest inventory across six imgtagplus-fork test modules. The results cover application runtime behavior, vector converter/rasterization, XMP metadata sidecars, image scanning, and tagger embedding caching, while the VLM module was truncated. This gives a baseline for test coverage and next debugging or refactor targets.

## Facts
- Command ran in /Users/davec/Desktop/DXF/imgtagplus-fork and grepped tests/test_app_runtime.py, tests/test_converter.py, tests/test_metadata.py, tests/test_scanner.py, tests/test_tagger_cache.py, and tests/test_vlm.py for lines starting with def test, class, import, or from, showing the first 25 matches per file.
- tests/test_app_runtime.py imports argparse, pathlib.Path, unittest.mock MagicMock and patch, pytest, and imgtagplus.app._format_runtime/run; it tests zero-padding formatting, XMP writing on happy path, continue-on-error, zero-image progress callback, unknown-model fallback to clip, progress callbacks, overwrite replacement, SVG tagging via rasterization, SVG/no-vector skipping, invalid vector errors, and native raster being untouched by the vector path.
- tests/test_converter.py imports imgtagplus.converter and scanner IMAGE_EXTENSIONS/scan; it tests SVG/DXF detection, rejection of non-vector extensions and renamed raster/SVG/DXF files, malformed SVG, wrong XML root, empty and missing files, SVG/DXF rasterization including pixel checks and real DXF fixtures, invalid SVG raising, scanner vector discovery, single-vector input, and vector extensions included in image extensions.
- tests/test_metadata.py imports imgtagplus.metadata; it tests XMP sidecar creation with escaped tags, merging vs overwriting existing tags, malformed XML returning empty, ignoring non-subject RDF li items, building XMP with all tags and packet markers, default sidecar path in the image directory, sorted tag reads, and missing sidecar returning empty.
- tests/test_scanner.py imports imgtagplus.scanner.scan; it tests single-image resolved paths, non-recursive directory filtering/sorting, recursive nested inclusion, rejecting non-images, and missing path raising FileNotFound.
- tests/test_tagger_cache.py imports numpy and imgtagplus.tagger.Tagger and defines dummy/failing tokenizer and text session classes; it tests precompute_tag_embeddings using a disk cache.
- tests/test_vlm.py output is truncated after line 3, so its imports and test names were not captured.

## Concepts
- pytest
- Python
- XMP metadata sidecars
- SVG/DXF rasterization
- image scanning
- embedding disk cache
- unittest mock and patch

## Files
- `tests/test_app_runtime.py`
- `tests/test_converter.py`
- `tests/test_metadata.py`
- `tests/test_scanner.py`
- `tests/test_tagger_cache.py`
- `tests/test_vlm.py`

_Importance: 3 · Confidence: 1_
