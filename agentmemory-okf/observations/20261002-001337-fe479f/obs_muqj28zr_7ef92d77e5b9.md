---
type: CommandRun
title: Inspected model selection, profiler, server, deps, and temp file usage
description: imgtagplus-fork codebase exploration via terminal grep/sed/python
resource: agentmemory://observation/obs_muqj28zr_7ef92d77e5b9
tags: ["model selection and AVAILABLE_MODELS registry", "FastAPI uvicorn web server", "temporary directory management with tempfile and shutil.rmtree", "ezdxf and PIL image/DXF dependencies", "commandrun"]
timestamp: 2026-10-02T05:33:38.436853+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

Ran a composite terminal command to understand how imgtagplus selects and loads tagging models, confirmed the profiler's AVAILABLE_MODELS registry with clip as default/recommended, checked the FastAPI/uvicorn entry point, verified ezdxf and PIL versions, and traced temporary directory creation/cleanup in converter.py for SVG and DXF conversion.

## Facts
- imgtagplus/app.py imports AVAILABLE_MODELS from imgtagplus.profiler at line 33
- app.py resolves model_id from args, falls back to "clip" with warning on unknown model (lines 183-199)
- profiler.py defines AVAILABLE_MODELS dict starting at line 16; "clip" entry has min_ram_gb 1.0 and recommended True
- profiler.py also lists "florence-2-base" (microsoft/Florence-2-base) with ~2-3GB VRAM/RAM usage
- server.py runs FastAPI app under uvicorn for local web UI (lines 770-776)
- Installed dependencies: ezdxf 1.4.4, PIL 12.3.0
- converter.py uses tempfile.mkdtemp with prefixes "imgtagplus-svg-" and "imgtagplus-dxf-", cleaned via shutil.rmtree

## Concepts
- model selection and AVAILABLE_MODELS registry
- FastAPI uvicorn web server
- temporary directory management with tempfile and shutil.rmtree
- ezdxf and PIL image/DXF dependencies

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/profiler.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/converter.py`

_Importance: 5 · Confidence: 1_
