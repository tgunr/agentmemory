---
type: FileRead
title: Read pyproject.toml for imgtagplus project
description: /Users/davec/Desktop/DXF/imgtagplus-fork/pyproject.toml
resource: agentmemory://observation/obs_muptq5jp_a531172a625e
tags: ["pyproject.toml", "Python packaging", "setuptools", "project metadata", "dependency management", "fileread"]
timestamp: 2026-10-01T17:44:23.698079+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 2
confidence: 1
---
# Summary

Read the pyproject.toml manifest for the imgtagplus fork, revealing a Python 3.10+ project that bundles CLIP/ONNX AI image tagging with XMP sidecar output. The file defines build metadata, 13 runtime dependencies including torch and transformers, a CLI entry point, and tool configurations for pytest and ruff.

## Facts
- Project name: imgtagplus, version 1.0.0, MIT license, requires Python >= 3.10
- Description: Bulk AI image tagger using CLIP (ONNX) — writes XMP sidecar files for DAM compatibility
- Dependencies: onnxruntime, Pillow, numpy, psutil, huggingface-hub, fastapi, optimum[onnxruntime], uvicorn, torch, transformers, einops, timm, textual
- Console script entry point: imgtagplus = imgtagplus.cli:main
- Package data includes static/**/*; pytest configured with tests/ path; ruff lint line-length 120 selecting E, F, I

## Concepts
- pyproject.toml
- Python packaging
- setuptools
- project metadata
- dependency management

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/pyproject.toml`

_Importance: 2 · Confidence: 1_
