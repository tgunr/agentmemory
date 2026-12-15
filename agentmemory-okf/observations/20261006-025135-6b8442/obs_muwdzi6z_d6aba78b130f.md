---
type: FileRead
title: Read Architecture Documentation
description: Exploring the system structure and module layout
resource: agentmemory://observation/obs_muwdzi6z_d6aba78b130f
tags: ["FastAPI", "ONNX Runtime", "CLIP zero-shot tagging", "Florence-2 VLM", "XMP sidecars", "Textual TUI", "SSE (Server-Sent Events)", "fileread"]
timestamp: 2026-10-06T07:58:09.365437+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 5
confidence: 1
---
# Summary

The user read the ARCHITECTURE.md file to understand the high-level structure of ImgTagPlus. This provides a roadmap of the core modules, including the CLI, TUI, FastAPI server, and the orchestration layer.

## Facts
- The project has three main entry points: CLI (cli.py), TUI (tui.py), and a FastAPI web server (server.py).
- Core orchestration is handled by app.py, which manages model resolution, scanning, and tagging.
- Tagging backends include a CLIP-based ONNX tagger (tagger.py) and a Florence-2 caption-driven tagger (vlm.py).
- Metadata is managed via XMP sidecar files through metadata.py.
- The TUI uses Textual (tui.tcss) and has the command palette currently disabled.

## Concepts
- FastAPI
- ONNX Runtime
- CLIP zero-shot tagging
- Florence-2 VLM
- XMP sidecars
- Textual TUI
- SSE (Server-Sent Events)

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/docs/ARCHITECTURE.md`
- `imgtagplus/cli.py`
- `imgtagplus/tui.py`
- `imgtagplus/server.py`
- `imgtagplus/app.py`
- `imgtagplus/tagger.py`
- `imgtagplus/vlm.py`

_Importance: 5 · Confidence: 1_
