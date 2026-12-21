---
type: FileRead
title: Read rpc_dispatch.py JSON-RPC dispatch module
description: tui_gateway RPC admission, retirement gating, and worker dispatch
resource: agentmemory://observation/obs_mvworjof_d01b8ca68aa1
tags: ["JSON-RPC dispatch", "backend retirement", "RPC contract validation", "transport binding", "contextvars copy_context", "fileread"]
timestamp: 2026-10-31T17:39:36.156048+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 5
confidence: 1
---
# Summary

Read the RPC dispatch module implementing JSON-RPC admission and worker dispatch for tui_gateway. It enforces backend retirement (error 5035), validates method contracts and parameters (errors -32601/4000), maps ProfileUnavailableError and ConfigBackendUnavailable to 4064, and routes requests either inline or to a thread pool with transport binding and context propagation.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/rpc_dispatch.py
- handle_request checks backend retirement via retirement.work() and returns error 5035 when retiring
- _handle_admitted_request normalizes requests, resolves methods from _methods, validates params/results via _contracts, returns -32601 for unknown methods and 4000 for param failures
- ProfileUnavailableError and ConfigBackendUnavailable both map to error 4064; ConfigBackendUnavailable is a deliberate SystemExit
- dispatch() routes long handlers to a worker pool (returns None) and other requests inline; binds transport via bind_transport
- Long handlers require retirement.acquire() before enqueueing; pool workers use contextvars.copy_context() to inherit the bound transport
- Server response frames (clarify, approval) are resolved via server_requests.resolve_response and produce no outbound response

## Concepts
- JSON-RPC dispatch
- backend retirement
- RPC contract validation
- transport binding
- contextvars copy_context

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/rpc_dispatch.py`

_Importance: 5 · Confidence: 1_
