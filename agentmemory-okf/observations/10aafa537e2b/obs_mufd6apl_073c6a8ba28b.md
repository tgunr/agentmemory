---
type: FileRead
title: Read tui_gateway/server.py approval/request helpers
description: Lines 700-780: approval payload building, open requests, connection/approval pending payloads, emit approval
resource: agentmemory://observation/obs_mufd6apl_073c6a8ba28b
tags: ["approval flow", "TUI gateway", "request redaction", "reconnect snapshot", "compute host bridge", "fileread"]
timestamp: 2026-09-24T10:03:21.654502+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

Read a section of the TUI gateway server covering approval and pending-request helpers. These functions construct redacted, client-safe approval payloads, snapshot open server requests for reconnect/activate flows (including compute-host mirroring), and emit queue-backed approval requests whose lifecycle is owned by tools.approval.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/server.py
- _approval_request_payload builds client-safe payload; choices default to ["once"], conditionally appends "session" (unless smart_denied or allow_session is False) and "always" (unless allow_permanent is False), then appends "deny"
- Command field is redacted via gateway.run._redact_approval_command
- _open_requests returns server_requests.open_requests(sid), falling back to session's mirrored _compute_host_open_request under turn isolation
- _pending_connection_request_payload reads live.current operation for session_key and returns operation.request_payload()
- _pending_approval_request_payload calls tools.approval.get_pending_gateway_approval(session_key) and wraps via _approval_request_payload
- _emit_approval_request sends queue-backed approval request; response resolves queue entry, resolution withdraws request with request.cancel

## Concepts
- approval flow
- TUI gateway
- request redaction
- reconnect snapshot
- compute host bridge

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 4 · Confidence: 1_
