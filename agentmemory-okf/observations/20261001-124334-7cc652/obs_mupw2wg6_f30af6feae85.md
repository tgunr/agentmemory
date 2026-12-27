---
type: FileRead
title: Read BASELINE.md for imgtagplus fork project
description: /Users/davec/Desktop/DXF/imgtagplus-fork/BASELINE.md
resource: agentmemory://observation/obs_mupw2wg6_f30af6feae85
tags: ["imgtagplus", "CLIP ViT-B/32", "ONNX Runtime", "XMP sidecar files", "DXF support gap", "SVG support gap", "Florence-2 VLM", "FastAPI Web UI", "fileread"]
timestamp: 2026-10-01T18:50:17.664863+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

Read the project baseline document to understand the imgtagplus fork state, repository layout, supported image formats, classification settings, and known gaps. The document confirms the project lacks SVG and DXF support, which is the target of the planned classification work.

## Facts
- Baseline established 2026-10-01 by Kanban task t_9f55ed61
- Working clone: /Users/davec/Desktop/DXF/imgtagplus-fork; branch feature/classification based on upstream/main @ 88e4caf
- Project: ImgTagPlus v1.0.0 bulk AI image tagger using CLIP ViT-B/32 via ONNX Runtime, writes XMP sidecars
- Supported formats: jpg, jpeg, png, webp, tiff, tif, bmp, gif; gap: no SVG, no DXF support
- Classification gap task t_5054147f must add SVG and DXF by converting to raster for analyzer
- Default model: Xenova/clip-vit-base-patch32; optional Florence-2 VLM caption mode (florence-2-base|florence-2-large)
- Vocabulary in imgtagplus/tags.py lacks CNC/laser/DXF-specific tags
- Runtime: Python >= 3.10, baseline venv Python 3.13 (uv-managed .venv/)
- Baseline verification: 55 pytest passed, 0 failed; smoke test processed 1/1 PNG with tag flag in ~2.3s, peak RAM ~1.2 GB
- Known issue: pytest-asyncio not declared as dev dep, async server tests fail on bare install

## Concepts
- imgtagplus
- CLIP ViT-B/32
- ONNX Runtime
- XMP sidecar files
- DXF support gap
- SVG support gap
- Florence-2 VLM
- FastAPI Web UI
- Textual TUI
- uv venv Python 3.13

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/BASELINE.md`

_Importance: 5 · Confidence: 1_
