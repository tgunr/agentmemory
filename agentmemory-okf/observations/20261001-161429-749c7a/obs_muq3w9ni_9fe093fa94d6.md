---
type: FileRead
title: Read run() pipeline function in imgtagplus/app.py
description: Lines 112-150 of the tagging application entry point
resource: agentmemory://observation/obs_muq3w9ni_9fe093fa94d6
tags: ["tagging pipeline", "model resolution", "FlorenceTagger", "CLIP tagger", "resource monitoring", "fileread"]
timestamp: 2026-10-01T22:29:05.112450+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 3
confidence: 1
---
# Summary

Read lines 112+ of imgtagplus/app.py revealing the run() orchestrator function. It configures logging, resolves the model identity (internal key or Hugging Face ID with clip fallback), discovers images via scan(), starts a resource monitor, then conditionally loads either a CLIP-based Tagger or FlorenceTagger VLM based on model type. This is the central entry point for the batch image tagging pipeline.

## Facts
- run(args, progress_callback) -> int executes the full tagging pipeline and returns an exit code
- Model ID resolution checks AVAILABLE_MODELS, falls back to matching raw Hugging Face IDs, then defaults to "clip"
- Supports two model types: "tagger" loads imgtagplus.tagger.Tagger and precomputes TAGS embeddings; otherwise loads imgtagplus.vlm.FlorenceTagger with resolved HF ID
- Image discovery uses scan(args.input, recursive=args.recursive) and handles FileNotFoundError/ValueError
- A Monitor() resource monitor is started before model loading

## Concepts
- tagging pipeline
- model resolution
- FlorenceTagger
- CLIP tagger
- resource monitoring

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 3 · Confidence: 1_
