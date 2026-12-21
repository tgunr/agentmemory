---
type: FileRead
title: Read ImgTagPlus FastAPI server.py
description: Local web UI server implementation for ImgTagPlus
resource: agentmemory://observation/obs_muqiwvbm_708df95efd2a
tags: ["FastAPI", "Server-Sent Events", "background job queue", "threading locks", "rate limiting", "image metadata sidecars", "XMP tags", "tag taxonomy", "fileread"]
timestamp: 2026-10-02T05:29:27.439174+00:00
source: agentmemory
session_id: 20261002_002841_3b850e
importance: 3
confidence: 1
---
# Summary

Read inspected server.py and captured its FastAPI and Server-Sent Events architecture for the ImgTagPlus web UI. It shows single background job serialization with locks and queues, an SSE semaphore, per-IP rate limiting, and a deliberate BaseException cancellation path. The output was truncated, so only early imports, constants, and helper definitions were observed.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py implements a FastAPI app titled "ImgTagPlus Web UI".
- The server is designed to keep one background tagging job active at a time and mirror logs/progress to the browser via Server-Sent Events so the frontend can remain simple and stateless.
- It mounts /static from static_dir = Path(__file__).parent / "static" and calls static_dir.mkdir(exist_ok=True).
- It imports uvicorn and FastAPI response types including FileResponse, HTMLResponse, and StreamingResponse, plus HTTPException and Request.
- It defines QUEUE_MAXSIZE = 1000, log_queue and progress_queue queues, _job_lock, _job_state_lock, _sse_semaphore = asyncio.Semaphore(5), _stop_requested, and per-client rate-limit tracking with _RATE_LIMIT_WINDOW = 10 seconds.
- JobCancelledError inherits from BaseException rather than Exception so it is not swallowed by the except Exception handler in app.run that absorbs per-callback errors.
- Imports include app_run from imgtagplus.app, DEFAULT_LOG_DIR from imgtagplus.logger, metadata functions compute_file_hash, read_tag_sidecar, read_xmp_tags, sidecar_path_for_image, and write_tag_sidecar.
- It also imports profiler functions get_model_recommendations and get_profiler_summary, scanner values IMAGE_EXTENSIONS and scan, and tag functions including TaxonomyError, _deletion_axis, build_feedback_artifact, make_deletion, make_override, make_user_tag, merge_sidecar, merge_tags, normalize_key, taxonomy_summary, and validate_axis_key.
- Helpers include _is_processing returning _job_lock.locked(), _mark_job_started recording an ISO timestamp and monotonic start time and resetting _last_job_runtime_seconds under _job_state_lock, and the start of _current_runtime_seconds.
- The read output is truncated after the start of _current_runtime_seconds, so only the early portions of server.py were captured.

## Concepts
- FastAPI
- Server-Sent Events
- background job queue
- threading locks
- rate limiting
- image metadata sidecars
- XMP tags
- tag taxonomy

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 3 · Confidence: 1_
