---
type: CommandRun
title: Inspected imgtagplus FastAPI server structure
description: Viewed server.py header and located taxonomy API and models endpoint
resource: agentmemory://observation/obs_muq2tg8q_c0bf550f5cea
tags: ["FastAPI server", "Server-Sent Events", "taxonomy API", "REST endpoint", "commandrun"]
timestamp: 2026-10-01T21:58:54.073308+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 4
confidence: 1
---
# Summary

The developer inspected the first 58 lines of imgtagplus/server.py and grepped for key API definitions. The file is a FastAPI server for the local ImgTagPlus web UI that manages background tagging jobs and exposes taxonomy and model endpoints. The grep located the taxonomy section at line 322 and the /api/models endpoint at lines 521-522.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
- Lines 1-58 show FastAPI server imports including uvicorn, FastAPI, HTTPException, Request, FileResponse, HTMLResponse, StreamingResponse, StaticFiles
- Server mirrors logs/progress to browser via Server-Sent Events and keeps a single background tagging job alive at a time
- Line 322 marks "# Taxonomy / editable-tag API" section
- Line 521 defines @app.get("/api/models") and line 522 defines async def get_models()
- Imports from imgtagplus.tags include TaxonomyError, build_feedback_artifact, make_override, make_user_tag, merge_tags, normalize_key, taxonomy_summary, validate_axis_key

## Concepts
- FastAPI server
- Server-Sent Events
- taxonomy API
- REST endpoint

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 4 · Confidence: 1_
