---
type: FileRead
title: Inspected /api/tag endpoint and CLI argument definitions
description: Read imgtagplus/server.py lines 568-640 and imgtagplus/cli.py lines 230-346
resource: agentmemory://observation/obs_muqighw5_5fa59e85eaa4
tags: ["FastAPI endpoint", "background worker", "job locking", "rate limiting", "argparse CLI", "progress queue", "fileread"]
timestamp: 2026-10-02T05:16:43.537606+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

Read the FastAPI tagging endpoint and CLI argument parser to understand how the server validates requests, enforces single-job concurrency via a lock, streams progress through a queue, and maps HTTP parameters to CLI arguments for the background worker.

## Facts
- POST /api/tag validates input path, applies per-IP rate limit (10), and acquires a non-blocking job lock (HTTP 409 if a tagging job is already running)
- The endpoint clamps threshold to [0.0, 1.0] and max_tags to [1, 200], defaults model_id to "clip", and resets _stop_requested to False before starting
- progress_callback enqueues progress items to progress_queue and raises JobCancelledError if _stop_requested is set
- run_worker() constructs an argparse.Namespace from request fields including input_timeout=30, silent=True, continue_on_error=True
- CLI defines --start-server, --stop-server, --restart-server flags for server management
- CLI defines headless I/O arguments: -i/--input (Path), -r/--recursive, -o/--output-dir (Path)
- Workdir: /Users/davec/Desktop/DXF/imgtagplus-fork

## Concepts
- FastAPI endpoint
- background worker
- job locking
- rate limiting
- argparse CLI
- progress queue

## Files
- `imgtagplus/server.py`
- `imgtagplus/cli.py`

_Importance: 5 · Confidence: 1_
