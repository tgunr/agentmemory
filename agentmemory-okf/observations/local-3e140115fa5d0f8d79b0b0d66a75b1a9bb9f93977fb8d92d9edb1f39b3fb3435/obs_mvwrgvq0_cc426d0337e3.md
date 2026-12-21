---
type: FileRead
title: Read native_flow.py OAuth 2.0 native app authorization store
description: Viewed first 80 lines of gateway-brokered RFC 8252 implementation via sed
resource: agentmemory://observation/obs_mvwrgvq0_cc426d0337e3
tags: ["OAuth 2.0 for Native Apps (RFC 8252)", "PKCE (RFC 7636)", "gateway brokered authorization", "in-memory token store", "constant-time comparison", "fileread"]
timestamp: 2026-10-31T18:55:17.395701+00:00
source: agentmemory
session_id: local-3e140115fa5d0f8d79b0b0d66a75b1a9bb9f93977fb8d92d9edb1f39b3fb3435
importance: 7
confidence: 1
---
# Summary

Read the top of native_flow.py to understand the gateway's OAuth 2.0 native app authorization flow. The code shows a thread-safe, in-memory store for PKCE-bound one-time codes with per-IP pending caps, TTLs, and custom exceptions. This is security-relevant infrastructure for how desktop clients authenticate through the gateway.

## Facts
- File path: ~/.hermes/hermes-agent/hermes_cli/dashboard_auth/native_flow.py
- Implements gateway-brokered OAuth 2.0 for Native Apps (RFC 8252); desktop cannot be a direct upstream IDP client
- Gateway acts as authorization server to desktop and OAuth client to the Portal
- Desktop PKCE pair (cv_d, cc_d) + state flows through /auth/native/authorize and /auth/native/token
- Key functions: register_pending, complete_pending, redeem_code
- Constants: _PENDING_TTL_SECONDS=600, _CODE_TTL_SECONDS=120, _MAX_ENTRIES=256, _MAX_PENDING_PER_IP=8
- Thread-safe stores: _pending (broker_state -> _Pending) and _issued (gw_code -> _IssuedCode) guarded by threading.Lock
- Exceptions: NativeFlowError, PendingNotFound, CodeInvalid
- _s256 implements RFC 7636 S256 transform; _gc_locked performs expiration garbage collection
- Uses constant-time handle comparison, 256-bit handles, no secret logging, time.time patchable in tests

## Concepts
- OAuth 2.0 for Native Apps (RFC 8252)
- PKCE (RFC 7636)
- gateway brokered authorization
- in-memory token store
- constant-time comparison

## Files
- `~/.hermes/hermes-agent/hermes_cli/dashboard_auth/native_flow.py`

_Importance: 7 · Confidence: 1_
