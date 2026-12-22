---
type: FileRead
title: Read imgtagplus pyproject.toml
description: Project metadata and dependencies for AI image tagger
resource: agentmemory://observation/obs_mupt1cxx_fd1f5179e871
tags: ["pyproject.toml", "Python packaging", "setuptools", "CLIP", "ONNX", "XMP sidecar", "DAM", "AI image tagging", "fileread"]
timestamp: 2026-10-01T17:25:06.880226+00:00
source: agentmemory
session_id: 20261001_122432_0d184a
importance: 2
confidence: 1
---
# Summary

Read the pyproject.toml for the imgtagplus project, a Python AI image tagging tool using CLIP via ONNX that outputs XMP sidecar files. The file defines project metadata, dependencies (including torch, transformers, optimum, fastapi, textual), a console entry point, and tool configurations for pytest and ruff. This establishes the project's packaging structure and runtime requirements.

## Facts
- Path: /Users/davec/Desktop/DXF/imgtagplus/pyproject.toml
- Project: imgtagplus v1.0.0, MIT license, Python >=3.10
- Description: Bulk AI image tagger using CLIP (ONNX), writes XMP sidecar files for DAM compatibility
- Build backend: setuptools.build_meta, requires setuptools>=68.0 and wheel
- Key dependencies: onnxruntime, Pillow, numpy, psutil, huggingface-hub, fastapi, optimum[onnxruntime], uvicorn, torch, transformers>=4.44.2<6.0.0, einops, timm, textual
- Console script: imgtagplus = imgtagplus.cli:main
- Package data includes static/**/*; pytest configured with tests/ path; ruff lint with line-length 120, select E F I

## Concepts
- pyproject.toml
- Python packaging
- setuptools
- CLIP
- ONNX
- XMP sidecar
- DAM
- AI image tagging

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/pyproject.toml`

_Importance: 2 · Confidence: 1_
