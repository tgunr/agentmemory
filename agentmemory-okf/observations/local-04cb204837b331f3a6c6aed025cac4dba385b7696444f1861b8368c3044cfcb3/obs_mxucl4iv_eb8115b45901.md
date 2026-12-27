---
type: Search
title: Store error-to-HTTP mapping in api_server_authority_runs.py
description: Grep inspection of retry/admission semantics in Hermes gateway API server
resource: agentmemory://observation/obs_mxucl4iv_eb8115b45901
tags: ["admission control / admission_conflict", "retryable HTTP errors and Retry-After header", "x-should-retry header", "AuthorityRefusal exception handling", "aiohttp web.json_response", "OpenAI-compatible error format", "store error mapping storage_unavailable", "search"]
timestamp: 2026-12-19T11:42:33.511481+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 4
confidence: 1
---
# Summary

The agent searched api_server_authority_runs.py to understand how store refusals become HTTP responses, specifically the difference between admission conflicts (non-retryable queued state) and retryable storage unavailability. This clarifies retry semantics for the gateway's store-backed API surface.

## Facts
- store_error_response (defined around line 22) maps AuthorityRefusal exceptions to their own reason, and all other failures to 'storage_unavailable'.
- admission_queued reason returns 503 with header x-should-retry: false and no Retry-After, because the request was accepted and still queued (not retryable).
- Other store reasons use _STORE_ERROR_STATUS mapping with a 409 default; when status is 503 it adds Retry-After: 1 header.
- continued_session (lines ~37-49) wraps continued_api_session in asyncio.to_thread and converts AuthorityRefusal, sqlite3.Error, OSError, and STORE_FAILURES into a retryable 503 storage_unavailable response.
- run_admission function begins at line ~52.
- Responses use _openai_error for OpenAI-formatted error bodies via aiohttp web.json_response.

## Concepts
- admission control / admission_conflict
- retryable HTTP errors and Retry-After header
- x-should-retry header
- AuthorityRefusal exception handling
- aiohttp web.json_response
- OpenAI-compatible error format
- store error mapping storage_unavailable

## Files
- `/home/davec/.hermes/hermes-agent/gateway/platforms/api_server_authority_runs.py`

_Importance: 4 · Confidence: 1_
