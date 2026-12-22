---
type: Search
title: Located _concurrency_limited_response 429 logic in api_server.py
description: Grep in Hermes agent gateway platform code for the concurrency-limit response helper
resource: agentmemory://observation/obs_mxucihbu_92d9081ae1ae
tags: ["concurrency limiting", "HTTP 429 rate limiting", "ContextVar request reservation", "Starlette/FastAPI web response", "Retry-After header", "search"]
timestamp: 2026-12-19T11:40:30.138533+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 3
confidence: 1
---
# Summary

A grep was run to inspect how the API gateway enforces concurrent-run limits. The found helper returns a 429 rate-limit response when the shared active-work count reaches the configured cap, while accounting for the in-flight request's own reservation. This detail matters for understanding 429 behavior and concurrency accounting in the Hermes gateway.

## Facts
- `_concurrency_limited_response` is defined at /home/davec/.hermes/hermes-agent/gateway/platforms/api_server.py:3433, returning Optional[web.Response].
- It returns None (no limit) when `self._max_concurrent_runs` is 0 or negative, and otherwise uses `self.active_agent_work_count()` as the inflight count.
- If `_api_agent_request_reservation` context var has an active reservation, inflight is decremented by 1 so the current request's own reservation does not consume its last slot.
- When inflight is greater than or equal to the limit, it returns a 429 via `_error_response` with message "Too many concurrent runs (max {limit})", err_type "rate_limit_error", code "rate_limit_exceeded", and header Retry-After "1".
- The same adapter-owned work count used for shutdown draining includes admitted requests; the next method at line 3450 is the static `_bind_api_server_session(chat_id, session_key, session_id, profile, session_history_delivery)` documented as binding an API turn with push disabled and history delivery default-denied.

## Concepts
- concurrency limiting
- HTTP 429 rate limiting
- ContextVar request reservation
- Starlette/FastAPI web response
- Retry-After header

## Files
- `/home/davec/.hermes/hermes-agent/gateway/platforms/api_server.py`

_Importance: 3 · Confidence: 1_
