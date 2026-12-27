---
type: CommandRun
title: Inspect imgtagplus startup and model loading
description: Reviewed imgtagplus/app.py lines 130-330 via terminal sed
resource: agentmemory://observation/obs_mupzr4jg_44be74d42ca0
tags: ["Python CLI startup", "model resolution fallback", "imgtagplus tagger", "FlorenceTagger", "Hugging Face model IDs", "resource monitor", "image scanning", "commandrun"]
timestamp: 2026-10-01T20:33:06.743973+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 3
confidence: 1
---
# Summary

The command inspected the imgtagplus startup flow in app.py, covering model fallback, image scanning, resource monitoring, and tagger versus Florence model dispatch. This helps explain how CLI arguments and model configuration are turned into runtime behavior. The displayed range ended before the actual image-processing loop.

## Facts
- Command ran from /Users/davec/Desktop/DXF/imgtagplus-fork and printed imgtagplus/app.py lines 130-330 with numbered output.
- Startup resolves a model by iterating info/key, then falls back to AVAILABLE_MODELS["clip"] and logs an unknown model warning if no model_info is found.
- Logging covers model ID and Hugging Face model ID, recursive setting, threshold only for tagger models, max tags, silent, continue_on_error, log path, and run start time.
- Image discovery calls scan(args.input, recursive=args.recursive); FileNotFoundError or ValueError logs an error and returns 1, while no images logs a warning, calls progress_callback(0, 0, "") inside a try, and returns 0. After a successful scan it logs Images to process: len(images).
- A Monitor resource monitor is started before model loading.
- For tagger models it imports imgtagplus.tagger.Tagger, instantiates with model_dir and optional accelerator, then calls precompute_tag_embeddings(TAGS); the comment notes the original CLIP implementation caches on first run and does not accept model_id.
- For non-tagger models it imports imgtagplus.vlm.FlorenceTagger, logs the resolved Hugging Face ID, and passes model_info["id"] rather than the internal key, along with model_dir and optional accelerator.
- Model load failures log with exc_info=True, stop the monitor, and return 1.
- The captured output was truncated after the process-images section header, so image processing logic is not included.

## Concepts
- Python CLI startup
- model resolution fallback
- imgtagplus tagger
- FlorenceTagger
- Hugging Face model IDs
- resource monitor
- image scanning

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 3 · Confidence: 1_
