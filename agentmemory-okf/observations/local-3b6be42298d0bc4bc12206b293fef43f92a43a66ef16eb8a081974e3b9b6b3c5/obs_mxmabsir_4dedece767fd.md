---
type: CommandRun
title: MCP schema cache fingerprint and TTL logic in schema.py
description: Inspection of config_fingerprint, _load_all, get_cached_entry, and write_cache_entry in ~/.hermes/hermes-agent/tools/mcp/schema.py
resource: agentmemory://observation/obs_mxmabsir_4dedece767fd
tags: ["MCP schema cache", "config fingerprint hashing", "TTL cache invalidation", "SHA-256 hashing", "Python caching", "commandrun"]
timestamp: 2026-12-13T20:17:09.411427+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 3
confidence: 1
---
# Summary

The agent inspected MCP schema cache functions in the hermes-agent codebase to understand how tool schemas are fingerprinted and cached. The fingerprint covers only server connection and tool filter settings, and cache entries expire based on a configurable TTL. This is relevant for diagnosing stale or invalidated MCP schema caches.

## Facts
- config_fingerprint(config) builds a payload from command, args, url, transport, and sorted tools_include/tools_exclude, JSON-dumps it with sorted keys and compact separators, then returns sha256 hexdigest truncated to 16 chars.
- _load_all reads the cache file at _cache_path with utf-8-sig encoding and returns an empty dict if the file is missing or invalid JSON.
- get_cached_entry(server_name, fingerprint) acquires _cache_lock, returns None if the entry is not a dict or its fingerprint differs, and returns None when TTL expires: elapsed milliseconds since written_at is greater than or equal to ttl_ms.
- write_cache_entry(server_name, fingerprint, tools, utility_tools=None, ttl_ms=None, cache_scope=None) stores an entry containing fingerprint, tools, and utility_tools defaulting to an empty list, with optional ttl_ms and cache_scope fields.

## Concepts
- MCP schema cache
- config fingerprint hashing
- TTL cache invalidation
- SHA-256 hashing
- Python caching

## Files
- `/Users/davec/.hermes/hermes-agent/tools/mcp/schema.py`

_Importance: 3 · Confidence: 1_
