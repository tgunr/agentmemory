---
type: FileRead
title: Read /api/tag endpoint implementation in server.py
description: imgtagplus-fork server tagging route handler
resource: agentmemory://observation/obs_muqhtdhb_34dcf474b465
tags: ["FastAPI POST endpoint", "rate limiting", "job lock / mutual exclusion", "background worker", "progress callback", "fileread"]
timestamp: 2026-10-02T04:58:44.732830+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 6
confidence: 1
---
# Summary

Read lines 558-646 of server.py showing the /api/tag POST endpoint that handles tagging requests. The endpoint validates rate limits and input paths, acquires a job lock to prevent concurrent jobs, drains existing queues, then launches a background worker using app_run with a progress callback for real-time progress tracking and cancellation support.

## Facts
- Endpoint POST /api/tag validates tag requests and launches a single background worker
- Rate limit enforced via _check_rate_limit(client_ip, 10), returning 429 if exceeded
- Job concurrency guarded by _job_lock, returning 409 if a tagging job is already in progress
- Request fields: input (required path), model_id (default "clip"), threshold (0-1, default 0.25), max_tags (1-200, default 20), recursive, output_dir, accelerator, overwrite
- Worker runs via app_run(args, progress_callback=progress_callback) with argparse.Namespace configuration
- Progress callback enqueues progress updates to progress_queue and checks _stop_requested for cancellation
- Worker result tracked in worker_result dict with status and message fields

## Concepts
- FastAPI POST endpoint
- rate limiting
- job lock / mutual exclusion
- background worker
- progress callback

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 6 · Confidence: 1_
