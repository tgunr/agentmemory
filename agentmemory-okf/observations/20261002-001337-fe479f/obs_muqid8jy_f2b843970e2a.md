---
type: FileRead
title: Baseline documentation for imgtagplus fork repository
description: Read /Users/davec/Desktop/DXF/imgtagplus-fork/BASELINE.md establishing project context and gaps
resource: agentmemory://observation/obs_muqid8jy_f2b843970e2a
tags: ["repository baseline", "imgtagplus", "CLIP ONNX Runtime", "XMP sidecar", "DXF support gap", "feature/classification branch", "fileread"]
timestamp: 2026-10-02T05:14:11.468369+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

Read the BASELINE.md file which documents the imgtagplus fork repository layout, project scope, supported formats, classification settings, runtime requirements, and baseline verification results. The document explicitly identifies the gap that SVG and DXF formats are unsupported and must be rasterized for the analyzer, which is the target of upcoming classification work.

## Facts
- Repository is a fork of flatdotcodes/imgtagplus, working clone at /Users/davec/Desktop/DXF/imgtagplus-fork, branch feature/classification based on upstream/main @ 88e4caf
- ImgTagPlus v1.0.0 is a bulk AI image tagger using CLIP ViT-B/32 via ONNX Runtime, writes XMP sidecars, with FastAPI Web UI, Textual TUI, file watcher, headless CLI, and optional Florence-2 VLM caption mode
- Supported image extensions are jpg, jpeg, png, webp, tiff, tif, bmp, gif; SVG and DXF are missing and must be added by classification task t_5054147f
- Default model is clip (Xenova/clip-vit-base-patch32), threshold 0.25, max-tags 20, vocabulary in imgtagplus/tags.py lacks CNC/laser/DXF-specific terms
- Baseline verification: Python 3.13 venv, 55 pytest tests passed, smoke test processed 1 PNG in ~2.3s with ~1.2 GB peak RAM and valid XMP sidecar output

## Concepts
- repository baseline
- imgtagplus
- CLIP ONNX Runtime
- XMP sidecar
- DXF support gap
- feature/classification branch

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/BASELINE.md`

_Importance: 5 · Confidence: 1_
