---
type: CommandRun
title: Grep done/result_status in imgtagplus server.py
description: Ran in /Users/davec/Desktop/DXF/imgtagplus-fork
resource: agentmemory://observation/obs_muqk02ny_1d591adcbbaf
tags: ["background worker status reporting", "FastAPI POST endpoint", "tagging job lock", "result_status", "commandrun"]
timestamp: 2026-10-02T05:59:56.540431+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

A terminal command searched for completion-status markers and displayed the tagging startup endpoint in imgtagplus/server.py. The results show how the server emits done and result_status fields for worker progress and how /api/tag validates requests and launches a single background tagging job under a job lock. This reveals the job-status reporting pattern used by the tagging service.

## Facts
- File imgtagplus/server.py contains done/result_status patterns at lines 685-687 and 733-735
- Line 685: "type": "done"; line 687: "result_status": worker_result["status"]
- Line 733: "done": is_done; line 735: "result_status": prog.get('result_status')
- Lines 568-596 define @app.post("/api/tag") async def start_tagging which validates input, applies rate limit, acquires _job_lock, and calls _drain_queue(log_queue)
- The endpoint accepts input, model_id (default "clip"), threshold (0-1), max_tags (1-200), recursive, output_dir, accelerator, and overwrite

## Concepts
- background worker status reporting
- FastAPI POST endpoint
- tagging job lock
- result_status

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
