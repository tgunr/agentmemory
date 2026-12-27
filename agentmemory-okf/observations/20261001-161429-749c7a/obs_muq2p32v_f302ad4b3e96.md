---
type: FileRead
title: Read app.py lines 120-179: model selection and pipeline startup
description: imgtagplus fork application entry point
resource: agentmemory://observation/obs_muq2p32v_f302ad4b3e96
tags: ["model resolution fallback", "image scanning pipeline", "resource monitoring", "lazy model loading", "CLIP tagger", "fileread"]
timestamp: 2026-10-01T21:55:30.389207+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

Read the middle section of app.py showing the core processing pipeline: resolving the model ID with fallback to CLIP, logging configuration, discovering input images, starting a resource monitor, and lazily loading a Tagger model. The file is 313 lines total and the read was truncated at line 179.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py (313 total lines, 11783 bytes)
- Lines read: 120-179 via offset=120, limit=60
- Model ID resolution: checks AVAILABLE_MODELS by key, falls back to matching by "id" field, defaults to "clip" if unknown
- Logs model info, recursive flag, threshold (for tagger type), max_tags, silent, continue_on_error, log file, and run start time
- Image discovery via scan(args.input, recursive=args.recursive); returns exit code 1 on scan failure, 0 if no images found
- Resource monitor (Monitor class) is started before model loading
- Tagger model loaded lazily from imgtagplus.tagger with model_dir and accelerator args; note mentions original CLIP caches on first run without model_id arg
- Read was truncated; hint suggests continuing at offset=180

## Concepts
- model resolution fallback
- image scanning pipeline
- resource monitoring
- lazy model loading
- CLIP tagger

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
