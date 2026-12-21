---
type: FileRead
title: Browser Use cloud provider config resolution
description: Read lines 60-104 of browser-use provider.py to inspect availability and managed vs direct config logic.
resource: agentmemory://observation/obs_mudtvcpy_640c850239de
tags: ["Browser Use cloud browser provider", "managed tool gateway", "Nous gateway auth", "browser provider configuration", "direct API key vs managed mode", "fileread"]
timestamp: 2026-09-23T08:15:12.161723+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 3
confidence: 1
---
# Summary

The inspected code implements Browser Use as a cloud browser backend with strict selection behavior between a direct API key and a managed Nous tool gateway. This matters because provider availability and configuration determine whether browser tools use direct credentials or managed gateway credentials. The file continues beyond the read window, so remaining config handling was not observed.

## Facts
- File /Users/davec/.hermes/hermes-agent/plugins/browser/browser_use/provider.py defines BrowserUseBrowserProvider(CloudBrowserProvider) at line 60, with provider_id "browser-use", label "Browser Use", release_method "patch", release_path "/browsers/{session_id}", and setup_tag None.
- setup_tag None hides the Browser Use row from the picker because it activates tools/browser_use_cli.py, but it remains registered for the Nous gateway path and legacy cloud_provider configs.
- is_available returns true when _get_config_or_none(refresh_token=False) is not None.
- _get_config_or_none lazily imports peek_nous_access_token and resolve_managed_tool_gateway from tools.managed_tool_gateway, plus NOUS_MANAGED_PROVIDER and read_selection from tools.tool_backend_helpers; _managed_config calls resolve_managed_tool_gateway("browser-use", token_reader=None if refresh_token else peek_nous_access_token) and returns api_key managed.nous_user_token, base_url managed.gateway_origin.rstrip("/"), and managed_mode True.
- Config selection reads BROWSER_USE_API_KEY via get_secret, read_selection("browser"), and builds direct as api_key, base_url _BASE_URL, managed_mode False; selected NOUS_MANAGED_PROVIDER returns managed config only, any other non-None selection returns direct only when api_key exists, and never-configured falls back to direct when api_key exists else managed config.
- The read covered lines 60-104 of 183 total lines, file size 8124 bytes, truncated; continuation hint was offset=105.

## Concepts
- Browser Use cloud browser provider
- managed tool gateway
- Nous gateway auth
- browser provider configuration
- direct API key vs managed mode

## Files
- `/Users/davec/.hermes/hermes-agent/plugins/browser/browser_use/provider.py`

_Importance: 3 · Confidence: 1_
