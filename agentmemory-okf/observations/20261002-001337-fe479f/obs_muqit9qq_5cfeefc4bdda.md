---
type: Search
title: Profiler API and app tagger imports inspected
description: Grep of imgtagplus/profiler.py and imgtagplus/app.py to map profiling functions and tagger loading
resource: agentmemory://observation/obs_muqit9qq_5cfeefc4bdda
tags: ["Python grep inspection", "module imports and lazy imports", "model registry and profiler API", "tagger abstraction", "search"]
timestamp: 2026-10-02T05:26:39.503809+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 3
confidence: 1
---
# Summary

The inspection mapped the profiling module's public API and how app.py consumes it, revealing a lazy tagger import path. This helps understand model-type branching and avoids loading the tagger dependency unless needed.

## Facts
- imgtagplus/profiler.py defines get_system_specs() at line 43, get_model_recommendations() at line 72, and get_profiler_summary() at line 97.
- imgtagplus/app.py imports AVAILABLE_MODELS from imgtagplus.profiler at line 33.
- app.py also imports converter, metadata, Monitor, scanner.scan, tags, and logger modules near the top.
- _tag_with at app.py line 94 dispatches to tagger.tag_image and conditionally uses precompute_tag_embeddings when present on the tagger.
- Tagger is imported lazily from imgtagplus.tagger only when model_info["type"] == "tagger", at app.py lines 234-238, using Tagger(model_dir=args.model_dir, accelerator=getattr(args, "accelerator", None)).

## Concepts
- Python grep inspection
- module imports and lazy imports
- model registry and profiler API
- tagger abstraction

## Files
- `imgtagplus/profiler.py`
- `imgtagplus/app.py`

_Importance: 3 · Confidence: 1_
