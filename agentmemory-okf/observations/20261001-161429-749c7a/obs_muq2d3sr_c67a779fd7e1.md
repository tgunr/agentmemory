---
type: FileRead
title: Tagging job submission logic in server.py
description: Lines 570-659 of imgtagplus server
resource: agentmemory://observation/obs_muq2d3sr_c67a779fd7e1
tags: ["FastAPI job submission handler", "File tagging worker", "argparse.Namespace", "Job locking / concurrency control", "Progress callback pattern", "fileread"]
timestamp: 2026-10-01T21:46:11.448123+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

Read server.py lines 570-659 revealing the POST tagging job submission handler. It validates input paths, acquires a job lock to prevent concurrent runs, defines a cancellable progress callback, and spawns a worker that executes app_run with argparse.Namespace arguments, handling completion, failure, cancellation, and empty scan results.

## Facts
- Validates input path exists before starting a job, raising HTTP 400 if invalid or non-existent (lines 576-581)
- Uses _job_lock to prevent concurrent tagging jobs, returning HTTP 409 if a job is already in progress (lines 583-584)
- Resets global _stop_requested flag at job start (lines 592-593)
- progress_callback raises JobCancelledError when _stop_requested is True (lines 597-598)
- run_worker builds argparse.Namespace and calls app_run with progress_callback (lines 614-639)
- Handles exit codes, empty scans, cancellation, and generic exceptions in the worker (lines 640-659)

## Concepts
- FastAPI job submission handler
- File tagging worker
- argparse.Namespace
- Job locking / concurrency control
- Progress callback pattern

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
