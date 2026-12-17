---
type: FileRead
title: Read browser_use_cli.py source
description: Examining CDP resolution logic in the browser CLI tool
resource: agentmemory://observation/obs_mudtt59o_be275f6a8a4e
tags: ["CDP (Chrome DevTools Protocol)", "browser automation", "backend resolution precedence", "managed chromium", "lightpanda", "fileread"]
timestamp: 2026-09-23T08:13:29.193709+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 5
confidence: 1
---
# Summary

The user is inspecting the logic responsible for connecting the CLI harness to a browser instance via CDP. This includes understanding how the system decides between Lightpanda, managed Chromium, or external cloud providers.

## Facts
- The code defines several CDP (Chrome DevTools Protocol) resolution functions: `_resolve_managed_chromium_cdp`, `_resolve_local_engine_cdp`, and `_resolve_backend_cdp`.
- `_resolve_managed_chromium_cdp` uses `_run_browser_command` to get the `cdp-url` from Hermes' packaged Chromium.
- There is a fallback mechanism: `_resolve_local_engine_cdp` checks Lightpanda first, then managed Chromium.
- `_resolve_backend_cdp` follows a specific precedence: manual env overrides, `BROWSER_CDP_URL`, then cloud providers via `_get_session_info()`.
- The variable `_PRIVATE_BROWSER_SENTINEL` is used to indicate a private browser instance is active for a cache key.

## Concepts
- CDP (Chrome DevTools Protocol)
- browser automation
- backend resolution precedence
- managed chromium
- lightpanda

## Files
- `/Users/davec/.hermes/hermes-agent/tools/browser_use_cli.py`

_Importance: 5 · Confidence: 1_
