---
type: FileRead
title: Inspect MCP manager lazy-registration and connect-failure code
description: ~/.hermes/hermes-agent/tools/mcp/manager.py lines 220-260, 426-470
resource: agentmemory://observation/obs_mxz27hwd_9f67ba7941c5
tags: ["MCP server management", "lazy registration", "schema cache", "connect failure handling", "fileread"]
timestamp: 2026-12-22T18:50:52.381941+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 4
confidence: 1
---
# Summary

Read two regions of the MCP manager to understand lazy-server deferral and connect-failure handling. Lazy servers are gated per-server (default OFF) and can be registered from a valid schema-cache entry without a live connection; failures are recorded with cooldown and stderr-tail diagnostics.

## Facts
- File inspected: tools/mcp/manager.py in ~/.hermes/hermes-agent
- _resolve_server_lazy reads per-server mcp_servers.<name>.lazy key, default OFF, via _parse_boolish
- _note_connect_failure records failed connect under _store.lock: clears connecting, stores connect_errors message, records failure cooldown
- _stderr_tail_note returns operator-facing child stderr tail from mcp-stderr.log for "Connection closed" diagnostics
- _register_lazy_from_cache registers lazy:true servers from schema cache (get_cached_entry) without connecting; falls back to eager on missing/stale cache or registration failure
- _discover_all connects every candidate server concurrently with bounded concurrency

## Concepts
- MCP server management
- lazy registration
- schema cache
- connect failure handling

## Files
- `tools/mcp/manager.py`

_Importance: 4 · Confidence: 1_
