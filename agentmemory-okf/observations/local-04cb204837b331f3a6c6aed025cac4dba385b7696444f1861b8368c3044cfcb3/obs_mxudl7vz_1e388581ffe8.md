---
type: FileRead
title: Mock Hermes API server for PopClip testing
description: Python mock backend implementing the INTEGRATION.md contract with auth, logging, and failure injection
resource: agentmemory://observation/obs_mxudl7vz_1e388581ffe8
tags: ["mock API server", "Python http.server", "Bearer authentication", "error injection", "smoke testing", "PopClip extension", "Hermes integration", "fileread"]
timestamp: 2026-12-19T12:10:37.487588+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 3
confidence: 1
---
# Summary

The observation captured the implementation of a mock Hermes API server used to test the PopClip extension without a real Hermes backend. It provides the minimal integration contract plus deterministic failure injection so smoke tests can assert exact request payloads and error behavior.

## Facts
- Python mock Hermes API server built on http.server ThreadingHTTPServer, run on a configurable port (usage shows port 8643)
- Bearer auth against MOCK_API_KEY (default "mock-key"); wrong key returns 401 with a gateway_auth_error envelope
- Endpoints: POST /v1/runs returns 202 with run_id, status, replayed; POST /v1/chat/completions returns 200 OpenAI-style completion; GET /health returns 200; GET /seen returns every recorded request
- Each request is recorded with method, path, Authorization header, Idempotency-Key, X-Hermes-Session-Key, and parsed JSON body
- Failure injection via query flags: status=429 with retry_after, status=503, status=500, and delay=seconds before responding; invalid JSON returns 400
- Designed for smoke testing via MOCK_HERMES_URL=http://127.0.0.1:8643 and node tools/smoke-test.js

## Concepts
- mock API server
- Python http.server
- Bearer authentication
- error injection
- smoke testing
- PopClip extension
- Hermes integration

## Files
- `tools/mock-hermes.js`

_Importance: 3 · Confidence: 1_
