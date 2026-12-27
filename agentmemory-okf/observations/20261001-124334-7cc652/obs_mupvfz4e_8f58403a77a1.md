---
type: FileRead
title: Read project dependency manifests
description: requirements.txt, requirements-clip.txt, and pyproject.toml in imgtagplus-fork
resource: agentmemory://observation/obs_mupvfz4e_8f58403a77a1
tags: ["Python packaging", "dependency management", "fileread"]
timestamp: 2026-10-01T18:32:28.043995+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 4
confidence: 1
---
# Summary

The command inspected the repository's Python dependency configuration. It confirms the package metadata, supported Python version, CLI entry point, and runtime dependency set used by imgtagplus.

## Facts
- pyproject.toml defines project name imgtagplus version 1.0.0
- requires-python is >=3.10
- console script entry point is imgtagplus = imgtagplus.cli:main
- pyproject dependencies include onnxruntime, Pillow, numpy, psutil, huggingface-hub, fastapi, optimum[onnxruntime], uvicorn, torch, transformers, einops, timm, and textual
- requirements.txt includes -r requirements-full.txt
- requirements manifests list onnxruntime, Pillow, numpy, psutil, huggingface-hub, fastapi, and uvicorn

## Concepts
- Python packaging
- dependency management

## Files
- `requirements.txt`
- `requirements-clip.txt`
- `pyproject.toml`

_Importance: 4 · Confidence: 1_
