---
type: CommandRun
title: Inspect project dependencies in requirements-full.txt and pyproject.toml
description: imgtagplus-fork at /Users/davec/Desktop/DXF/imgtagplus-fork
resource: agentmemory://observation/obs_mupvvw8f_f1f8ff49a341
tags: ["Python dependencies", "pyproject.toml", "requirements files", "commandrun"]
timestamp: 2026-10-01T18:44:50.797256+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 2
confidence: 1
---
# Summary

Inspected the full dependency set for the imgtagplus-fork project. The dependency list combines CLIP-related requirements with PyTorch/transformers/timm/optimum/onnxruntime stack plus a FastAPI/uvicorn server and textual TUI, with no optional dependency groups.

## Facts
- requirements-full.txt includes requirements-clip.txt plus optimum[onnxruntime]>=0.109.0, torch>=2.1.0, transformers>=4.44.2<6.0.0, einops>=0.7.0, timm>=0.9.12
- pyproject.toml project.dependencies includes onnxruntime>=1.16.0, Pillow>=10.0.0, numpy>=1.24.0, psutil>=5.9.0, huggingface-hub>=0.20.0, fastapi>=0.109.0, optimum[onnxruntime]>=0.109.0, uvicorn>=0.27.0, torch>=2.1.0, transformers>=4.44.2<6.0.0, einops>=0.7.0, timm>=0.9.12, textual>=0.60.0
- No optional-dependencies defined in pyproject.toml

## Concepts
- Python dependencies
- pyproject.toml
- requirements files

## Files
- `requirements-full.txt`
- `pyproject.toml`

_Importance: 2 · Confidence: 1_
