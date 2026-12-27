---
type: FileRead
title: run_worker exit-code handling in imgtagplus/server.py
description: Lines 622-652 of imgtagplus/server.py
resource: agentmemory://observation/obs_muqkd2u3_b657c1e667d3
tags: ["worker process", "exit code handling", "progress callback", "fileread"]
timestamp: 2026-10-02T06:10:03.289110+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 2
confidence: 1
---
# Summary

Read the worker execution path in imgtagplus/server.py to locate where the "Job exited with code" failure message originates. The run_worker function assembles CLI-style arguments, invokes app_run with a progress callback, and treats any nonzero exit code as a failed job.

## Facts
- run_worker() builds an argparse.Namespace with input, recursive, threshold, max_tags, silent=True, continue_on_error=True, log_file=None, model_dir=None, model_id, output_dir, accelerator, overwrite, input_timeout=30
- Enqueues an initial progress message "Scanning files..." with current=0, total=0 before running
- Calls app_run(args, progress_callback=progress_callback) and stores return value as exit_code
- If exit_code != 0, sets worker_result["status"] = "failed" and message "Job exited with code {exit_code}. Check terminal output for details."

## Concepts
- worker process
- exit code handling
- progress callback

## Files
- `imgtagplus/server.py`

_Importance: 2 · Confidence: 1_
