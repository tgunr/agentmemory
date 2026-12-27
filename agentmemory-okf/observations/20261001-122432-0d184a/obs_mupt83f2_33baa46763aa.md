---
type: file_write
title: Wrote BASELINE.md for imgtagplus fork project
description: write_file created baseline documentation at /Users/davec/Desktop/DXF/imgtagplus-fork/BASELINE.md
resource: agentmemory://observation/obs_mupt83f2_33baa46763aa
tags: ["file write", "baseline documentation", "imgtagplus fork", "GitHub fork", "CLIP ONNX image tagger", "file_write"]
timestamp: 2026-10-01T17:30:21.130559+00:00
source: agentmemory
session_id: 20261001_122432_0d184a
importance: 5
confidence: 1
---
# Summary

A write_file operation created BASELINE.md documenting the imgtagplus fork setup, repository layout, project capabilities, supported formats, classification settings, runtime requirements, baseline verification results, and known failures. This serves as the foundation for planned classification work adding SVG and DXF support.

## Facts
- Wrote 4291 bytes to /Users/davec/Desktop/DXF/imgtagplus-fork/BASELINE.md; directories created; file verified
- Baseline established 2026-10-01 by Kanban task t_9f55ed61
- Upstream: https://github.com/flatdotcodes/imgtagplus; Origin fork: git@github.com:tgunr/imgtagplus.git
- Working clone: /Users/davec/Desktop/DXF/imgtagplus-fork; Original checkout: /Users/davec/Desktop/DXF/imgtagplus
- Branch: feature/classification based on upstream/main @ 88e4caf; remotes: origin (push), upstream (fetch only)
- Project: ImgTagPlus v1.0.0 bulk AI image tagger using CLIP ViT-B/32 via ONNX Runtime; writes XMP sidecars
- Supported image extensions: jpg, jpeg, png, webp, tiff, tif, bmp, gif; gap: no SVG or DXF support
- Baseline verification: 55 pytest passed, 0 failed; imgtagplus --version → 1.0.0; smoke test processed 1/1 PNG with ~2.3 s and ~1.2 GB peak RAM
- Known issues: pytest-asyncio not declared as dev dependency; IMAGE_EXTENSIONS lacks .svg/.dxf; node_modules tracked in git

## Concepts
- file write
- baseline documentation
- imgtagplus fork
- GitHub fork
- CLIP ONNX image tagger

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/BASELINE.md`

_Importance: 5 · Confidence: 1_
