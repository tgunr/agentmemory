---
type: FileRead
title: Browser Use cloud browser provider module read
description: Read /Users/davec/.hermes/hermes-agent/plugins/browser/browser_use/provider.py (lines 1-89 visible)
resource: agentmemory://observation/obs_mudtmfg1_8dc54aec22dc
tags: ["cloud browser provider", "dual authentication", "idempotency keys", "Nous tool gateway", "Browser Use API", "fileread"]
timestamp: 2026-09-23T08:08:15.790112+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 5
confidence: 1
---
# Summary

Read the Browser Use cloud browser provider implementation, which supports dual authentication via direct API key or managed Nous tool gateway. The module includes idempotency key management for session creation retries and conditional availability based on config resolution. This matters because it defines how browser sessions are provisioned and released through the cloud backend.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/plugins/browser/browser_use/provider.py
- Class BrowserUseBrowserProvider extends CloudBrowserProvider with provider_id "browser-use"
- Dual auth: direct BROWSER_USE_API_KEY first, managed Nous tool gateway second unless tool_gateway.browser: gateway flips it
- Managed mode idempotency uses _pending_create_keys dict with threading lock; gateway returns 409 "already in progress" for retried POSTs
- _BASE_URL is https://api.browser-use.com/api/v3; default managed timeout 5 minutes; default proxy country "us"
- _should_preserve_pending_create_key preserves key on 5xx or 409 with "already in progress" message; drops on other 4xx
- is_available checks _get_config_or_none(refresh_token=False) is not None
- Provider is hidden from picker (setup_tag=None) but registered for Nous gateway path and legacy cloud_provider configs

## Concepts
- cloud browser provider
- dual authentication
- idempotency keys
- Nous tool gateway
- Browser Use API

## Files
- `/Users/davec/.hermes/hermes-agent/plugins/browser/browser_use/provider.py`

_Importance: 5 · Confidence: 1_
