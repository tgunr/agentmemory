---
type: CommandRun
title: List tests directory and view pyproject.toml
description: Surveyed test suite layout and project configuration for imgtagplus-fork
resource: agentmemory://observation/obs_mupz96md_2ffe437f2074
tags: ["Python packaging with pyproject.toml", "pytest configuration", "ruff linting", "CLIP ONNX image tagging", "XMP sidecar metadata", "commandrun"]
timestamp: 2026-10-01T20:19:09.633694+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 3
confidence: 1
---
# Summary

Ran a terminal command to list the tests directory and print pyproject.toml. This established the test suite structure and project metadata for the bulk AI image tagger using CLIP ONNX with XMP sidecar output.

## Facts
- Project root is /Users/davec/Desktop/DXF/imgtagplus-fork
- tests/ contains conftest.py, fixtures/, and test files: test_app_runtime.py, test_cli.py, test_converter.py, test_metadata.py, test_profiler.py, test_scanner.py, test_server_browse.py, test_server_images.py, test_server_tagging.py, test_tagger_cache.py, test_vlm.py
- pyproject.toml declares package imgtagplus version 1.0.0, Python >=3.10, MIT license, entry point imgtagplus = imgtagplus.cli:main, setuptools backend with package-data static/**/*
- Dependencies include onnxruntime, Pillow, numpy, psutil, huggingface-hub, fastapi, optimum[onnxruntime], uvicorn, torch, transformers (bounded below 6.0.0), einops, timm, ezdxf, matplotlib, textual
- pytest config: minversion 7.0, testpaths=tests, python_files=test_*.py, addopts=-q; ruff line-length 120 with lint rules E, F, I

## Concepts
- Python packaging with pyproject.toml
- pytest configuration
- ruff linting
- CLIP ONNX image tagging
- XMP sidecar metadata

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/pyproject.toml`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests`

_Importance: 3 · Confidence: 1_
