---
type: FileRead
title: Read test_server_tagging.py lines 101-203
description: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py
resource: agentmemory://observation/obs_mupu6bl4_9f1b840c44aa
tags: ["pytest", "FastAPI TestClient", "security headers", "Content Security Policy", "tagging API", "fileread"]
timestamp: 2026-10-01T17:56:58.021222+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 3
confidence: 1
---
# Summary

The agent read lines 101-203 of test_server_tagging.py, revealing pytest coverage for the tagging API including accelerator passthrough, security headers, CSP external scripts, health/status endpoints, and done-event handling for empty scans and worker crashes. This establishes expected API behavior and test fixtures used by the tagging client.

## Facts
- test_start_tagging_passes_manual_accelerator (lines 106-120) POSTs /api/tag with accelerator cpu and asserts captured args.accelerator == "cpu"
- test_security_headers_are_added_to_api_responses (lines 123-131) asserts X-Frame-Options DENY, X-Content-Type-Options nosniff, Referrer-Policy no-referrer, and CSP frame-ancestors 'none'
- test_index_uses_external_scripts_for_csp (lines 134-143) asserts no inline <script> and that /static/theme.js is loaded externally
- test_health_endpoint_reports_ok (lines 146-152) asserts GET /health returns {"status": "ok"}
- test_status_reports_runtime_details_when_idle (lines 155-165) asserts GET /api/status returns is_processing false with started_at, runtime_seconds null
- test_done_event_reports_empty_scan_when_no_images_processed (lines 168-183) checks progress_queue done event result_status == "empty_scan"
- test_done_event_reports_failed_when_worker_crashes (lines 186+) monkeypatches server.app_run to raise RuntimeError and inspects the done event

## Concepts
- pytest
- FastAPI TestClient
- security headers
- Content Security Policy
- tagging API

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py`

_Importance: 3 · Confidence: 1_
