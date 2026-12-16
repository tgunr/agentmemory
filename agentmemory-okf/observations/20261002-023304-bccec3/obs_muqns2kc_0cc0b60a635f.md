---
type: FileRead
title: Read app.py core logic
description: Inspecting image discovery and model loading orchestration
resource: agentmemory://observation/obs_muqns2kc_0cc0b60a635f
tags: ["resource monitoring", "vector rasterization", "VLM (Vision Language Model)", "CLIP tagger", "FlorenceTagger", "fileread"]
timestamp: 2026-10-02T07:45:41.625676+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 5
confidence: 1
---
# Summary

The user read the main application logic in app.py to understand how images are scanned, how AI models (CLIP vs VLM/Florence) are initialized, and how vector files are handled via rasterization.

## Facts
- The main loop handles both standard images and vector files via rasterization.
- Two model types are supported: 'tagger' (using imgtagplus.tagger.Tagger) and VLM (using imgtagplus.vlm.FlorenceTagger).
- A resource Monitor class is used to track system usage during processing.
- Vector files are rasterized into temporary PNGs before being passed to the tagger.

## Concepts
- resource monitoring
- vector rasterization
- VLM (Vision Language Model)
- CLIP tagger
- FlorenceTagger

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
