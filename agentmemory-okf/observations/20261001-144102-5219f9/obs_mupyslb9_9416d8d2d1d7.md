---
type: FileRead
title: Read app.py model loading and resolution logic
description: Lines 121-193+ of imgtagplus app.py
resource: agentmemory://observation/obs_mupyslb9_9416d8d2d1d7
tags: ["model ID resolution", "Hugging Face model ID", "Tagger vs FlorenceTagger", "AVAILABLE_MODELS", "resource monitor", "fileread"]
timestamp: 2026-10-01T20:06:15.522627+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

Read a section of app.py showing how the application resolves a model ID (internal key or Hugging Face ID), defaults to clip, selects between Tagger and FlorenceTagger based on model type, starts a resource monitor, loads the AI model, and begins image processing. This reveals the model loading architecture and error handling flow.

## Facts
- File read: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py, offset 121, limit 193
- Model ID resolution checks AVAILABLE_MODELS dict by internal key, then falls back to matching by Hugging Face ID value
- Unknown models default to "clip" with a warning log
- Two model types supported: "tagger" (imgtagplus.tagger.Tagger) and VLM (imgtagplus.vlm.FlorenceTagger)
- Tagger path calls precompute_tag_embeddings(TAGS); Florence path passes resolved hf_model_id
- Resource monitor (Monitor) is started before model loading and stopped on model load failure
- Image scanning occurs before model loading; scan failure returns exit code 1, empty results return 0

## Concepts
- model ID resolution
- Hugging Face model ID
- Tagger vs FlorenceTagger
- AVAILABLE_MODELS
- resource monitor

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
