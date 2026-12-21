---
type: FileRead
title: Browser Use provider session creation and credential selection
description: Read of provider.py lines 95-164 showing managed vs direct provider logic and session setup
resource: agentmemory://observation/obs_mudtusim_31a35861fb10
tags: ["Browser Use provider", "managed Nous gateway", "direct API key fallback", "idempotency key", "CDP URL", "session lifecycle", "error wrapping", "fileread"]
timestamp: 2026-09-23T08:14:45.979827+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 3
confidence: 1
---
# Summary

The inspected provider code defines credential and session creation behavior for Browser Use, including strict selection between direct API access and the managed Nous gateway. It shows idempotency handling, error wrapping, and returned session fields that matter for downstream browser orchestration.

## Facts
- The provider resolves browser configuration strictly: the selected managed Nous provider returns managed config, any other explicit selection returns direct config only when an API key exists, and no selection falls back to direct when an API key exists else managed.
- _get_config raises ValueError when the managed browser selection is unavailable/not entitled or unreachable, when another selection exists without BROWSER_USE_API_KEY, or when managed Nous tools are enabled but neither a direct key nor managed gateway config is available.
- create_session sends POST to base_url/browsers with JSON and X-Browser-Use-API-Key; managed mode adds X-Idempotency-Key from a pending create key for the task and uses default managed timeout/proxy country payload.
- Managed requests propagate network errors raw via wrap_errors=False, while direct requests wrap errors; pending create keys are cleared on failure when the response does not preserve the key and on successful managed creation.
- The created session returns session_name, bb_session_id from id, cdp_url from cdpUrl or connectUrl or empty string, expires_at from timeoutAt, features.browser_use true, and external_call_id from x-external-call-id only in managed mode.
- The code notes fixed server-side session lifetime is retained so an expired CDP endpoint can be retired, and a plugin-compatibility section begins immediately after this block.

## Concepts
- Browser Use provider
- managed Nous gateway
- direct API key fallback
- idempotency key
- CDP URL
- session lifecycle
- error wrapping

## Files
- `/Users/davec/.hermes/hermes-agent/plugins/browser/browser_use/provider.py`

_Importance: 3 · Confidence: 1_
