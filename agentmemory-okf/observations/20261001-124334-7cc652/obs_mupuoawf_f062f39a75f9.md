---
type: FileRead
title: Read BASELINE.md for imgtagplus fork project
description: /Users/davec/Desktop/DXF/imgtagplus-fork/BASELINE.md
resource: agentmemory://observation/obs_mupuoawf_f062f39a75f9
tags: ["imgtagplus fork", "CLIP ViT-B/32 ONNX", "XMP sidecar files", "SVG DXF support gap", "Python 3.13 uv venv", "fileread"]
timestamp: 2026-10-01T18:10:56.935189+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

Read the BASELINE.md documentation establishing the imgtagplus fork project context, repository layout, current capabilities, and known gaps. The document confirms SVG and DXF support is missing and must be added by the classification task, and the tag vocabulary lacks CNC/laser/DXF-specific terms. Baseline verification passed (55 tests, successful smoke test), providing a stable foundation for upcoming work.

## Facts
- Repository layout: upstream https://github.com/flatdotcodes/imgtagplus (DO NOT MODIFY), origin git@github.com:tgunr/imgtagplus.git, working clone /Users/davec/Desktop/DXF/imgtagplus-fork, original checkout /Users/davec/Desktop/DXF/imgtagplus
- Branch: feature/classification based on upstream/main @ 88e4caf; remotes origin (push) and upstream (fetch only)
- Project: ImgTagPlus v1.0.0 bulk AI image tagger using CLIP ViT-B/32 via ONNX Runtime, writes XMP sidecars for DAM compatibility
- Components: FastAPI Web UI (server.py + static/), Textual TUI (tui.py), file watcher (monitor.py), headless CLI (cli.py:main), optional Florence-2 VLM caption mode (vlm.py)
- Supported image formats: jpg, jpeg, png, webp, tiff, tif, bmp, gif; gap: no SVG, no DXF support
- Classification settings: default model clip (Xenova/clip-vit-base-patch32), threshold 0.25, max-tags 20, vocabulary in imgtagplus/tags.py with no CNC/laser/DXF-specific terms yet
- Runtime: Python >= 3.10, baseline venv Python 3.13 (uv-managed), heavy deps include onnxruntime, Pillow, numpy, torch, transformers, textual
- Baseline verification: 55 passed, 0 failed pytest; imgtagplus --version → 1.0.0; smoke test processed 1/1 PNG with valid XMP sidecar in ~2.3s, peak RAM ~1.2 GB
- Known failure: no pytest-asyncio dev dep declared, async server tests fail on bare install

## Concepts
- imgtagplus fork
- CLIP ViT-B/32 ONNX
- XMP sidecar files
- SVG DXF support gap
- Python 3.13 uv venv

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/BASELINE.md`

_Importance: 5 · Confidence: 1_
