---
type: FileRead
title: Read API.md error responses and validation behavior (lines 220-259)
description: Continuation read of docs/API.md for imgtagplus-fork, covering endpoint error codes and runtime validation notes
resource: agentmemory://observation/obs_mupv6lz4_23724adbc72b
tags: ["API documentation", "HTTP status codes", "error handling", "job locking / concurrency", "sandbox path restrictions", "input validation", "fileread"]
timestamp: 2026-10-01T18:25:11.098928+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 3
confidence: 1
---
# Summary

The read captured the tail of an API error-response section plus a "Validation behavior worth noting" list and the start of "Runtime behavior" for the tagging endpoint. This documents concurrency locking, clamping semantics, and sandbox constraints that affect how clients should handle failures and inputs.

## Facts
- Document is /Users/davec/Desktop/DXF/imgtagplus-fork/docs/API.md, 395 total lines, 9812 bytes; this read showed lines 220-259 and was truncated (hint: use offset=260)
- Endpoint returns HTTP 409 when a tagging job is already in progress, 400 for invalid/missing input path, 403 for sandbox violation, and 429 for rate limit exceeded
- Example error payloads include {"detail": "A tagging job is already in progress"}, {"detail": "Invalid or non-existent path"}, {"detail": "Invalid or non-existent path: /bad/path"}, and {"detail": "Access denied: path outside sandbox"}
- Validation behavior: server acquires the job lock before parsing the body so concurrent callers see the busy error early; numeric values are clamped rather than rejected; missing/nonexistent input returns a JSON error payload instead of a 4xx validation response; both input and output_dir are sandbox-checked in web mode

## Concepts
- API documentation
- HTTP status codes
- error handling
- job locking / concurrency
- sandbox path restrictions
- input validation

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/docs/API.md`

_Importance: 3 · Confidence: 1_
