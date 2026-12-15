---
type: discovery
title: Project structure and dependency analysis
description: Explored imgtagplus directory to understand technology stack
resource: agentmemory://observation/obs_muokha29_93bfb04e6bfb
tags: ["CLIP (Contrastive Language-Image Pre-training)", "ONNX Runtime", "XMP sidecar files", "Digital Asset Management (DAM)", "Python dependency management", "Tailwind CSS", "discovery"]
timestamp: 2026-09-30T20:37:46.925250+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 5
confidence: 1
---
# Summary

I performed a directory listing and inspected the configuration files (pyproject.toml and package.json) for the imgtagplus project. This revealed a hybrid Python/Node.js project that uses CLIP for image analysis and generates XMP metadata for DAM compatibility.

## Facts
- Project name: imgtagplus (v1.0.0)
- Core functionality: Bulk AI image tagging using CLIP (ONNX) with XMP sidecar file output
- Backend/ML stack: Python 3.10+, ONNX Runtime, PyTorch, Transformers, FastAPI, Textual
- Frontend/Styling stack: Node.js, Tailwind CSS (via @tailwindcss/cli), shadcn
- Entry point: imgtagplus.cli:main

## Concepts
- CLIP (Contrastive Language-Image Pre-training)
- ONNX Runtime
- XMP sidecar files
- Digital Asset Management (DAM)
- Python dependency management
- Tailwind CSS

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/pyproject.toml`
- `/Users/davec/Desktop/DXF/imgtagplus/package.json`

_Importance: 5 · Confidence: 1_
