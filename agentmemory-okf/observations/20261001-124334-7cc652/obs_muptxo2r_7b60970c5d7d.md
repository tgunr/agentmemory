---
type: FileRead
title: Read project baseline documentation
description: Analyzing BASELINE.md for project architecture and status
resource: agentmemory://observation/obs_muptxo2r_7b60970c5d7d
tags: ["CLIP ViT-B/32", "ONNX Runtime", "XMP sidecar files", "FastAPI", "Florence-2 VLM", "rasterization", "DXF support", "SVG support", "fileread"]
timestamp: 2026-10-01T17:50:14.304240+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

The user read the project's baseline documentation to understand the architecture, dependencies, and current limitations. This establishes the context for the upcoming classification task, specifically noting the need to add SVG and DXF support.

## Facts
- Project: ImgTagPlus v1.0.0 (AI image tagger using CLIP/ONNX and Florence-2 VLM)
- Current functionality: Bulk tagging via Web UI (FastAPI), TUI (Textual), or CLI
- Missing functionality: No SVG or DXF support (planned work: convert to raster for analysis)
- Tech stack: Python 3.13 (uv), ONNX Runtime, FastAPI, Tailwind CSS, Pytest
- Upstream repository: https://github.com/flatdotcodes/imgtagplus
- Current branch: feature/classification
- Baseline status: 55 tests passed; requires manual installation of pytest-asyncio

## Concepts
- CLIP ViT-B/32
- ONNX Runtime
- XMP sidecar files
- FastAPI
- Florence-2 VLM
- rasterization
- DXF support
- SVG support

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/BASELINE.md`

_Importance: 5 · Confidence: 1_
