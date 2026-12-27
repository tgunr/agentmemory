---
type: FileRead
title: Mock Hermes API server read
description: Reading mock_hermes.py test utility for PopClip extension
resource: agentmemory://observation/obs_mxuefob3_b337d9f8d2db
tags: ["mock API server", "Hermes API contract", "failure injection", "Python http.server", "fileread"]
timestamp: 2026-12-19T12:34:18.447318+00:00
source: agentmemory
session_id: local-8e65b7d7d5d32fc93a69685b20cbc89acce166bd3b6992a042d2c5774fc0793d
importance: 3
confidence: 1
---
# Summary

Read the mock Hermes API server Python file used to test the PopClip extension without a real Hermes backend. The mock implements the documented contract including authentication, run/chat endpoints, request recording for payload assertions, and configurable failure injection for resilience testing.

## Facts
- File read: /home/davec/.hermes/kanban/workspaces/t_cfb53eb2/tools/mock_hermes.py via read_file, status ok, 51ms
- Mock Python server implementing Hermes API contract from INTEGRATION.md for testing without a real Hermes
- Endpoints: POST /v1/runs (202), POST /v1/chat/completions (200 OpenAI-style), GET /seen (recorded requests), GET /health
- Bearer auth against MOCK_API_KEY env var, returns Hermes error envelope on 401
- Failure injection via query flags: ?status=429&retry_after=0, ?status=503, ?status=500, ?delay=2
- Uses Python http.server ThreadingHTTPServer; records all requests (method, path, headers, parsed body) to SEEN list

## Concepts
- mock API server
- Hermes API contract
- failure injection
- Python http.server

## Files
- `/home/davec/.hermes/kanban/workspaces/t_cfb53eb2/tools/mock_hermes.py`

_Importance: 3 · Confidence: 1_
