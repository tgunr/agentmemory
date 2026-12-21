---
type: FileRead
title: Read imgtagplus pyproject.toml
description: /Users/davec/Desktop/DXF/imgtagplus-fork/pyproject.toml
resource: agentmemory://observation/obs_mupuik0n_cd3e28529f43
tags: ["pyproject.toml", "setuptools build backend", "CLIP ONNX image tagging", "XMP sidecar files", "DAM compatibility", "ruff linting", "pytest configuration", "fileread"]
timestamp: 2026-10-01T18:06:28.819999+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 4
confidence: 1
---
# Summary

Read the pyproject.toml for the imgtagplus fork, revealing a Python AI image-tagging application built on CLIP/ONNX with a FastAPI/uvicorn backend and Textual TUI. The file defines project metadata, dependencies, console scripts, package data, test configuration, and linting rules, establishing the project's technical stack and build configuration.

## Facts
- Project name: imgtagplus, version 1.0.0, license MIT
- Description: Bulk AI image tagger using CLIP (ONNX) that writes XMP sidecar files for DAM compatibility
- Requires Python >=3.10, build-backend is setuptools.build_meta
- CLI entry point: imgtagplus = imgtagplus.cli:main
- Key dependencies: onnxruntime, Pillow, numpy, psutil, huggingface-hub, fastapi, optimum[onnxruntime], uvicorn, torch, transformers, einops, timm, textual
- Package data includes static/**/*, tests configured under tests/ with pytest
- Ruff lint configured with line-length 120, selecting E, F, I rules

## Concepts
- pyproject.toml
- setuptools build backend
- CLIP ONNX image tagging
- XMP sidecar files
- DAM compatibility
- ruff linting
- pytest configuration

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/pyproject.toml`

_Importance: 4 · Confidence: 1_
