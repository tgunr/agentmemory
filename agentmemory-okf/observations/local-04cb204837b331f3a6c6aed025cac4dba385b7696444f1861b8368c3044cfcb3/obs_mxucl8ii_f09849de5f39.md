---
type: CommandRun
title: Found error status mapping in authority runs module
description: grep for _STORE_ERROR_STATUS in api_server_authority_runs.py
resource: agentmemory://observation/obs_mxucl8ii_f09849de5f39
tags: ["HTTP error status mapping", "AuthorityRefusal handling", "Retry-After header", "commandrun"]
timestamp: 2026-12-19T11:42:38.682486+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 5
confidence: 1
---
# Summary

A terminal grep located the _STORE_ERROR_STATUS dictionary and store_error_response function in the API server authority runs module. The mapping converts store failure reasons into appropriate HTTP status codes (400 for invalid params, 503 for runtime/storage/chain issues, 409 default), with special handling for admission_queued to prevent client-side retries.

## Facts
- File: /home/davec/.hermes/hermes-agent/gateway/platforms/api_server_authority_runs.py
- _STORE_ERROR_STATUS dict at line 18-19: invalid_params=400, runtime_draining=503, storage_unavailable=503, chain_moved=503
- store_error_response function at line 22 maps AuthorityRefusal reasons to HTTP responses
- Reason 'admission_queued' returns 503 without Retry-After and sets x-should-retry to prevent SDK retries
- Default status for unknown reasons is 409; 503 responses include Retry-After: 1 header
- Command exit code 0, no error

## Concepts
- HTTP error status mapping
- AuthorityRefusal handling
- Retry-After header

## Files
- `/home/davec/.hermes/hermes-agent/gateway/platforms/api_server_authority_runs.py`

_Importance: 5 · Confidence: 1_
