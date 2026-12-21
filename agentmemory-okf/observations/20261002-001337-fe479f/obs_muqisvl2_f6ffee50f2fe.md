---
type: CommandRun
title: Smoke test failed importing load_model from imgtagplus.profiler
description: Terminal run in /Users/davec/Desktop/DXF/imgtagplus-fork attempted CLIP model loading and tagging
resource: agentmemory://observation/obs_muqisvl2_f6ffee50f2fe
tags: ["Python ImportError", "imgtagplus.profiler", "imgtagplus.app", "CLIP ViT-B/32", "offline Hugging Face and Transformers mode", "smoke test", "commandrun"]
timestamp: 2026-10-02T05:26:21.156024+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 4
confidence: 1
---
# Summary

A smoke test tried to load a CLIP image-tagging model and classify derived tags, but it stopped at an import mismatch in the profiler module. This blocks verification of the current imgtagplus profiler API and suggests the smoke script needs the correct function name or import path.

## Facts
- Command ran from /Users/davec/Desktop/DXF/imgtagplus-fork using .venv/bin/python.
- It set HF_HUB_OFFLINE and TRANSFORMERS_OFFLINE to 1 and used model clip-vit-base-patch32 on CPU.
- The selected smoke image was /tmp/imgtagplus-smoke/smoke_test.png.
- The script tried to import load_model from imgtagplus.profiler and failed with ImportError: cannot import name 'load_model' from 'imgtagplus.profiler' (/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/profiler.py).
- It also intended to use _tag_with and _classify_derived_tags from imgtagplus.app after model loading.
- Exit code was 1; no model loading or tagging output was produced.

## Concepts
- Python ImportError
- imgtagplus.profiler
- imgtagplus.app
- CLIP ViT-B/32
- offline Hugging Face and Transformers mode
- smoke test

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/profiler.py`
- `/tmp/imgtagplus-smoke/smoke_test.png`

_Importance: 4 · Confidence: 1_
