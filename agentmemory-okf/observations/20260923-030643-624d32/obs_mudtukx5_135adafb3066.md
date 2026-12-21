---
type: FileRead
title: Read _get_cloud_provider caching logic in browser_tool_cloud.py
description: Inspecting profile-scoped cloud browser provider cache and generation-based invalidation
resource: agentmemory://observation/obs_mudtukx5_135adafb3066
tags: ["cloud browser provider caching", "profile-scoped cache key", "registry generation invalidation", "thread lock concurrency", "browser plugin registry", "explicit vs autodetect provider resolution", "fileread"]
timestamp: 2026-09-23T08:14:36.133645+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 5
confidence: 1
---
# Summary

Read the profile-scoped cloud browser provider cache implementation to understand how provider resolution is cached and invalidated. The cache uses a (profile scope, registry generation) composite key with a lock and a retry loop that discards results if the browser registry changes during resolution. Explicit provider instantiation is strict (unknown names raise ValueError) while transient instantiation failures are logged and return None for retry.

## Facts
- _get_cloud_provider() at line 45 returns Optional[CloudBrowserProvider] cached per active Hermes profile, keyed by (hermes_home_key(), registry generation).
- Uses _bt._cloud_provider_cache_lock; a cleared _cloud_provider_resolved boolean triggers a full reset of _cached_cloud_provider_scope and _cached_cloud_providers (tests / legacy reset path).
- Cache key is (scope, before_generation) from _bt._browser_registry_generation(scope=scope); a cache hit sets _cached_cloud_provider, _cloud_provider_resolved = True, and _cached_cloud_provider_scope then returns.
- On cache miss it clears the single-value cache, calls _resolve_cloud_provider_uncached(), and compares before/after generation; if the generation changed mid-resolution it loops (force reload) and discards the result.
- After a successful resolve, stale entries for the same scope are popped from _cached_cloud_providers and the new entry is stored under the original cache_key.
- _instantiate_explicit_cloud_provider(provider_key) at line 76 builds the provider named by browser.cloud_provider strictly: unregistered names raise ValueError via tools.tool_backend_helpers.selection_error; other exceptions are logged and return None so the next call retries.
- It calls _ensure_browser_plugins_loaded() and _registry_get_browser_provider(provider_key) before resolving.
- _autodetect_cloud_provider() begins at line 100.
- Command exit_code 0, grep -A 55 on /Users/davec/.hermes/hermes-agent/tools/browser_tool_cloud.py.

## Concepts
- cloud browser provider caching
- profile-scoped cache key
- registry generation invalidation
- thread lock concurrency
- browser plugin registry
- explicit vs autodetect provider resolution

## Files
- `/Users/davec/.hermes/hermes-agent/tools/browser_tool_cloud.py`

_Importance: 5 · Confidence: 1_
