---
type: FileRead
title: Read server tagging API tests
description: Inspecting tests/test_server_tagging.py for FastAPI tagging endpoint behavior
resource: agentmemory://observation/obs_mupynq8c_43499ae24618
tags: ["FastAPI", "pytest", "TestClient", "monkeypatch", "threading", "queue", "security headers", "Content-Security-Policy", "fileread"]
timestamp: 2026-10-01T20:02:28.616976+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 2
confidence: 1
---
# Summary

The read exposed the test suite for the imgtagplus server tagging API. It covers request validation, parameter clamping, accelerator forwarding, and security headers, which are useful for verifying future changes to the server behavior.

## Facts
- File path is /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py.
- Test file imports pytest, FastAPI TestClient, queue, threading, datetime, and pathlib, and imports imgtagplus.server as server.
- A tagging_client fixture monkeypatches server log_queue, progress_queue, _job_lock, job timing state, and threading.Thread to an immediate synchronous thread, and replaces server.app_run with a fake that records args and returns 0.
- Tests cover invalid tag path returning 400 with detail Invalid or non-existent path and /api/status showing is_processing false.
- Threshold and max_tags clamping is verified: threshold -5 becomes 0.0 and max_tags 10000 becomes 200.
- A manual accelerator value cpu is passed through to app_run arguments.
- API responses must include X-Frame-Options DENY, X-Content-Type-Options nosniff, Referrer-Policy no-referrer, and a Content-Security-Policy containing frame-ancestors none.
- Index page test asserts status 200 and no inline script tags, with external scripts for CSP.
- Read output was truncated after the index page test assertion.

## Concepts
- FastAPI
- pytest
- TestClient
- monkeypatch
- threading
- queue
- security headers
- Content-Security-Policy
- image tagging API

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py`

_Importance: 2 · Confidence: 1_
