---
type: CommandRun
title: Viewed Browser Use provider configuration logic
description: sed -n '80,175p' on provider.py
resource: agentmemory://observation/obs_mudts4t0_dce8ec716dcd
tags: ["Browser Use provider", "Nous Tool Gateway", "managed mode vs direct mode", "session creation", "commandrun"]
timestamp: 2026-09-23T08:12:41.937246+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 5
confidence: 1
---
# Summary

A terminal command extracted lines 80-175 of the Browser Use provider.py file, revealing the configuration resolution logic that chooses between managed Nous Tool Gateway mode and direct API key mode, along with session creation behavior including idempotency keys and managed timeout defaults.

## Facts
- File: /Users/davec/.hermes/hermes-agent/plugins/browser/browser_use/provider.py
- Lines 80-175 show managed vs direct configuration resolution for Browser Use
- Managed mode routes through Nous Tool Gateway; direct mode uses BROWSER_USE_API_KEY
- _get_config() validates provider selection and raises errors when credentials/gateway are missing
- create_session() POSTs to {base_url}/browsers, sets X-Idempotency-Key in managed mode, applies managed timeout/proxy defaults
- _headers() returns Content-Type and X-Browser-Use-API-Key
- Managed mode propagates network errors raw; direct mode wraps them

## Concepts
- Browser Use provider
- Nous Tool Gateway
- managed mode vs direct mode
- session creation

## Files
- `/Users/davec/.hermes/hermes-agent/plugins/browser/browser_use/provider.py`

_Importance: 5 · Confidence: 1_
