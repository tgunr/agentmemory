---
type: CommandRun
title: Read test_server_tagging.py contents
description: cat of imgtagplus-fork test file showing FastAPI server tagging tests
resource: agentmemory://observation/obs_mupyymi1_0c643b665675
tags: ["FastAPI TestClient", "pytest fixtures", "API endpoint testing", "security headers", "Content Security Policy", "commandrun"]
timestamp: 2026-10-01T20:10:56.998147+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 4
confidence: 1
---
# Summary

Read the contents of tests/test_server_tagging.py to understand server tagging test coverage. The file tests API endpoints for the imgtagplus server, including validation, parameter clamping, security headers, and CSP compliance using a test fixture that monkeypatches server modules.

## Facts
- Path: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py
- Uses FastAPI TestClient and pytest fixture tagging_client
- Fixture monkeypatches server internals including threading.Thread to run targets immediately
- Tests cover /api/tag invalid path (400), threshold/max_tags clamping (0.0 and 200), accelerator passthrough, security headers (X-Frame-Options DENY, X-Content-Type-Options nosniff, Referrer-Policy no-referrer, CSP frame-ancestors 'none'), external scripts in index, and health endpoint
- Output was truncated after test_health_endpoint_reports_ok

## Concepts
- FastAPI TestClient
- pytest fixtures
- API endpoint testing
- security headers
- Content Security Policy

## Files
- `tests/test_server_tagging.py`

_Importance: 4 · Confidence: 1_
