---
type: discovery
title: Project structure and dependency probe
description: Initial reconnaissance of imgtagplus-fork codebase
resource: agentmemory://observation/obs_muwe153c_fead37bc0564
tags: ["Python project structure", "CLIP ONNX inference", "XMP metadata", "CLI argument parsing", "discovery"]
timestamp: 2026-10-06T07:59:25.701033+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 4
confidence: 1
---
# Summary

The agent performed a batched probe to understand the project environment, dependencies, and key file locations. This establishes the baseline for development, confirming the Python version, CLI entry points, and the existence of the converter module.

## Facts
- Project name: imgtagplus (version 1.0.0)
- Core stack: Python 3.13.9, ONNX, CLIP, Pillow, Transformers, FastAPI
- CLI flags '--no-vector' and '--vector-px' exist in imgtagplus/cli.py
- Converter module is present at imgtagplus/converter.py
- Testing is managed via pytest
- Project uses setuptools and Ruff

## Concepts
- Python project structure
- CLIP ONNX inference
- XMP metadata
- CLI argument parsing

## Files
- `pyproject.toml`
- `imgtagplus/cli.py`
- `imgtagplus/converter.py`
- `CONTRIBUTING.md`

_Importance: 4 · Confidence: 1_
