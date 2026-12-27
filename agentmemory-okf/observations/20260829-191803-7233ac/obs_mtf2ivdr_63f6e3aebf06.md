---
type: Search
title: Search for "internal error" across hermes-agent repo
description: 153 matches found across code, tests, and sidecar
resource: agentmemory://observation/obs_mtf2ivdr_63f6e3aebf06
tags: ["JSON-RPC internal error", "fail-open error handling", "auth error classification", "Photon sidecar", "search"]
timestamp: 2026-08-30T00:25:30.205290+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 3
confidence: 1
---
# Summary

A broad search for "internal error" returned 153 matches across the hermes-agent repository. Notable usages include the JSON-RPC -32603 internal error response in tui_gateway/ws.py, fail-open preflight handling in cron/scheduler.py, auth-error classification exclusion in honcho plugin tests, and iMessage/Spectrum SDK error handling in the Photon sidecar.

## Facts
- cron/scheduler.py:5115 uses "fail-open: never block on a preflight-internal error" in exception handling
- tui_gateway/ws.py:502 returns JSON-RPC error code -32603 with message "internal error"
- tests/honcho_plugin/test_auth_recovery.py:234 asserts "HTTP 500 internal error" is not an auth error
- plugins/platforms/photon/sidecar/index.mjs:620 references iMessage internal error from Spectrum SDK CatchUpEvents failures
- tests/gateway/test_53175_cleanup_off_loop.py and test_35994_reset_button_deadlock.py reference internal errors in cleanup paths

## Concepts
- JSON-RPC internal error
- fail-open error handling
- auth error classification
- Photon sidecar

## Files
- `/Users/davec/.hermes/hermes-agent/cron/scheduler.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/ws.py`
- `/Users/davec/.hermes/hermes-agent/tests/honcho_plugin/test_auth_recovery.py`
- `/Users/davec/.hermes/hermes-agent/plugins/platforms/photon/sidecar/index.mjs`

_Importance: 3 · Confidence: 1_
