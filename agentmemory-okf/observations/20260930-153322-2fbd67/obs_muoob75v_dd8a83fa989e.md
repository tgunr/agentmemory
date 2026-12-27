---
type: CommandRun
title: Log tail + foreground server startup attempt
description: pytest test run against testserver; server.py fails to start in foreground
resource: agentmemory://observation/obs_muoob75v_dd8a83fa989e
tags: ["FastAPI test client", "pytest", "module import path", "CLIP text embeddings", "Florence VLM", "trust_remote_code", "commandrun"]
timestamp: 2026-09-30T22:25:01.696570+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 5
confidence: 1
---
# Summary

A pytest suite completed against the FastAPI test client, exercising image/tag/status/health endpoints with mixed 400/403/200 responses and successfully pre-computing 2-tag text embeddings. Attempting to launch server.py in the foreground failed because the script is nested under imgtagplus/ while importing the imgtagplus package, so PYTHONPATH/workdir does not resolve the package. A Florence model warning also indicates trust_remote_code is disabled for the custom model.

## Facts
- Log tail shows pytest run via testserver with endpoints /api/image, /api/tag, /api/status, /, /health returning 400, 403, and 200 status codes
- Text embeddings pre-computed for 2 tags, cached to clip_tag_embeddings_*.npy, shape (2, 3)
- Warning: Florence model "custom/florence-experiment" not in known list; trust_remote_code will NOT be enabled
- Foreground run `python3 imgtagplus/server.py` failed with ModuleNotFoundError at line 27: `from imgtagplus.app import run as app_run`
- Workdir was /Users/davec/Desktop/DXF/imgtagplus; server.py located under imgtagplus/ subdirectory, causing import path mismatch

## Concepts
- FastAPI test client
- pytest
- module import path
- CLIP text embeddings
- Florence VLM
- trust_remote_code

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py`
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus_20260930_154755.log`

_Importance: 5 · Confidence: 1_
