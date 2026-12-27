---
type: file_edit
title: Replace wait_job polling with SSE /api/stream consumption
description: E2E test helper /tmp/e2e_run.py: wait_job now reads job completion from /api/stream instead of polling /api/status
resource: agentmemory://observation/obs_muqk23j5_50dd7fa985b0
tags: ["SSE streaming", "httpx Client / stream", "/api/stream endpoint", "/api/status polling", "e2e test harness", "Python", "file_edit"]
timestamp: 2026-10-02T06:01:30.974728+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

The end-to-end test helper's wait_job was rewritten from a /api/status polling loop to an SSE client that consumes /api/stream until the job's terminal progress event with done=true arrives. This is needed because /api/status exposes no result data, and the worker's finally block retains the done event in progress_queue so a late connection still observes completion. The edit changes how the e2e harness detects and reports job outcomes and runtime.

## Facts
- Old wait_job polled GET {BASE}/api/status every 1.0s until status/result_status was completed, failed, stopped, empty_scan, or error, returning the full status JSON; on timeout returned {"status": "timeout", "raw": last}.
- New wait_job opens a persistent httpx.Client with base_url=BASE and httpx.Timeout(connect=5.0, read=None, write=5.0, pool=5.0), then streams GET /api/stream via stream_client.stream.
- SSE parsing: chunks accumulated in buffer, split on double newline "\n\n", only lines starting with "data: " are JSON-parsed (JSONDecodeError skipped), and a {"type":"progress","done":true} event returns {"status": result_status, "message": result_message, "runtime_seconds": runtime_seconds}.
- Failure/timeout handling: deadline exceeded returns {"status": "timeout", "raw": buffer[-400:]}; httpx.HTTPStatusError returns {"status": "stream_error", "raw": str(exc)}; stream exhaustion falls through to {"status": "stream_closed"}; stream_client always closed in finally.
- Rationale documented in docstring: /api/status only exposes is_processing with no result, so completion must come from the SSE progress event; the done event is enqueued by the worker's finally block and stays in progress_queue until consumed, so connecting after the POST still catches it even if the job already finished.
- Patch applied successfully with lint ok; tool reported modified file /tmp/e2e_run.py (resolved path /private/tmp/e2e_run.py, macOS /tmp symlink).

## Concepts
- SSE streaming
- httpx Client / stream
- /api/stream endpoint
- /api/status polling
- e2e test harness
- Python

## Files
- `/tmp/e2e_run.py`

_Importance: 5 · Confidence: 1_
