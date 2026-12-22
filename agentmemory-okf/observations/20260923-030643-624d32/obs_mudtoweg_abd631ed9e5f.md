---
type: FileRead
title: Read browser_tool_cloud.py cloud provider resolution module
description: /Users/davec/.hermes/hermes-agent/tools/browser_tool_cloud.py
resource: agentmemory://observation/obs_mudtoweg_abd631ed9e5f
tags: ["Cloud browser provider resolution", "Per-profile caching", "Process-lifetime memoization", "Generation-based cache invalidation", "Browser backend/engine selection", "Plugin discovery", "fileread"]
timestamp: 2026-09-23T08:10:11.077976+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 5
confidence: 1
---
# Summary

Read the cloud browser provider resolution module, which manages provider selection, caching, and engine/headed-mode flags for browser automation. The module uses per-profile scoped caching with generation-based invalidation and avoids import cycles by resolving facade state through _bt per call.

## Facts
- File split out of tools/browser_tool.py; handles cloud browser provider resolution (explicit browser.cloud_provider, auto-detect, per-profile cache), backend/engine selection, and headed-mode flags.
- Facade-owned state is read through _bt (tools.browser_tool, resolved per call) to avoid import cycles.
- _memo() provides process-lifetime caching on _bt for resolved flags; skips cache when HERMES_HOME override is set to prevent cross-profile leakage in multiplexed gateways.
- _ensure_browser_plugins_loaded() idempotently triggers plugin discovery for standalone scripts/tests.
- _get_cloud_provider() returns profile-scoped provider using a lock, generation-based cache invalidation, and per-scope cache keyed by (scope, registry generation).
- Imports cloud providers from agent.browser_provider, plugins.browser.browser_use.provider, plugins.browser.browserbase.provider, and helpers from tools.tool_backend_helpers and utils.

## Concepts
- Cloud browser provider resolution
- Per-profile caching
- Process-lifetime memoization
- Generation-based cache invalidation
- Browser backend/engine selection
- Plugin discovery

## Files
- `/Users/davec/.hermes/hermes-agent/tools/browser_tool_cloud.py`

_Importance: 5 · Confidence: 1_
