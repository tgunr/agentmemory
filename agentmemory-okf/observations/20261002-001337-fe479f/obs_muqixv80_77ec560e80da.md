---
type: CommandRun
title: Inspected /api/tag endpoint and rate limiting in server.py
description: imgtagplus/server.py lines 568-596 plus grep results
resource: agentmemory://observation/obs_muqixv80_77ec560e80da
tags: ["FastAPI rate limiting middleware", "background job lock / concurrency guard", "HTTP 429 Too Many Requests", "commandrun"]
timestamp: 2026-10-02T05:30:13.966840+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

The command examined the /api/tag route implementation and surrounding rate-limit code in imgtagplus/server.py. It confirmed a single-worker tagging pipeline with per-IP rate limiting (10 req/10s window), a global job lock preventing concurrent runs, and HTTP 429/409 error responses. No Pydantic request model is used; the handler parses JSON manually.

## Facts
- POST /api/tag endpoint validates request, checks rate limit, acquires job lock, then launches background tagging
- Rate limiting uses _rate_limits dict[str, collections.deque] with _RATE_LIMIT_WINDOW = 10 seconds
- _check_rate_limit(client_ip, 10) enforces 10 requests per window; returns HTTP 429 on violation
- A second rate check at line 234 uses limit 100
- Job concurrency is guarded by _job_lock.acquire(blocking=False), returning HTTP 409 if a job is in progress
- Endpoint reads body via await request.json() rather than a Pydantic BaseModel; no Request/BaseModel class definitions found in the scanned range
- Request fields include input, model_id (default "clip"), threshold (0-1), max_tags (1-200), recursive, output_dir, accelerator, overwrite

## Concepts
- FastAPI rate limiting middleware
- background job lock / concurrency guard
- HTTP 429 Too Many Requests

## Files
- `imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
