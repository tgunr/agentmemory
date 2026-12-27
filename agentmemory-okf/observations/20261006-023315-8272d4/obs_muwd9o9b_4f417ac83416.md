---
type: FileRead
title: Read pyproject.toml project configuration
description: imgtagplus package metadata and tooling config
resource: agentmemory://observation/obs_muwd9o9b_4f417ac83416
tags: ["project configuration", "Python packaging", "dependency management", "fileread"]
timestamp: 2026-10-06T07:38:04.171011+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 5
confidence: 1
---
# Summary

Read the project's pyproject.toml to understand package metadata, runtime dependencies, entry points, and tooling configuration. The project is a CLIP-based bulk image tagger producing XMP sidecars, with FastAPI/uvicorn and textual dependencies suggesting both web and TUI interfaces.

## Facts
- Project name is "imgtagplus", version 1.0.0, MIT license
- Description: Bulk AI image tagger using CLIP (ONNX) that writes XMP sidecar files for DAM compatibility
- Requires Python >=3.10
- CLI entry point: imgtagplus = imgtagplus.cli:main
- Dependencies include onnxruntime, Pillow, numpy, psutil, huggingface-hub, fastapi, optimum[onnxruntime], uvicorn, torch, transformers, einops, timm, textual, ezdxf, matplotlib
- Package data includes imgtagplus/static/**/*
- pytest configured: minversion 7.0, testpaths tests, python_files test_*.py, addopts -q
- ruff configured: line-length 120, select E, F, I; excludes .cache, build, node_modules

## Concepts
- project configuration
- Python packaging
- dependency management

## Files
- `pyproject.toml`

_Importance: 5 · Confidence: 1_
