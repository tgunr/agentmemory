---
type: CommandRun
title: Inspected MCP schema write-through cache and TTL logic
description: Terminal grep in ~/.hermes/hermes-agent found handler cache writer and schema TTL checks
resource: agentmemory://observation/obs_mxmabzt0_9f585becddc4
tags: ["MCP schema cache", "write-through cache", "TTL cache expiration", "pydantic snake_case and camelCase aliases", "config fingerprint with credential exclusion", "SEP-2549 tools/list cache hints", "commandrun"]
timestamp: 2026-12-13T20:17:18.852427+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 6
confidence: 1
---
# Summary

The terminal search mapped how MCP tool schemas are persisted and reused across startup. It clarified the write-through cache path, TTL expiry logic, snake_case/camelCase handling under MCP 2.0, and how connection identity excludes credentials while still separating differently authenticated profiles.

## Facts
- Command ran in ~/.hermes/hermes-agent and grepped tools/mcp/handlers.py around _write_schema_cache plus tools/mcp/*.py for SCHEMA_CACHE_TTL, _schema_cache_ttl, and ttl_ms, excluding tests.
- _write_schema_cache(name, server, config, should_register) writes the MCP manifest through a write-through cache so the next startup can register the server lazily without spawning it; the function is documented as never raising.
- The writer imports config_fingerprint and write_cache_entry from tools.mcp.schema, iterates server._tools, skips tools failing should_register, and normalizes input schema via mcp_field(t, "input_schema", "inputSchema") because MCP 2.0 renamed Tool fields to snake_case while camelCase remains only a serialization alias and bare camelCase getattr can return None on 2.x.
- Registration calls _write_schema_cache after successful registration when the registry scope does not start with editor-session, and passes execution_timeout from config; the relevant handler lines are around tools/mcp/handlers.py:1390-1393.
- tools/mcp/schema.py validates entry ttl_ms as int or float and treats the cache as expired when (time.time() - written_at) * 1000.0 is greater than or equal to ttl_ms; write_cache_entry accepts an optional ttl_ms float and stores it in the entry.
- SEP-2549 cache hints from the last tools/list are read as ttl_ms and cache_scope, with camelCase ttlMs/cacheScope handled in tools/mcp/connection.py:1571 and tools/mcp/events.py:103; handlers passes ttl_ms and cache_scope into the cached tool metadata around tools/mcp/handlers.py:1363.
- _connection_identity combines the route fingerprint with authentication/security settings and uses config_fingerprint, which deliberately excludes credentials so the schema cache can survive token rotation; profiles sharing a URL but differing in headers, env, auth, client certificates, or TLS policy are distinct identities.

## Concepts
- MCP schema cache
- write-through cache
- TTL cache expiration
- pydantic snake_case and camelCase aliases
- config fingerprint with credential exclusion
- SEP-2549 tools/list cache hints

## Files
- `~/.hermes/hermes-agent/tools/mcp/handlers.py`
- `~/.hermes/hermes-agent/tools/mcp/schema.py`
- `~/.hermes/hermes-agent/tools/mcp/connection.py`
- `~/.hermes/hermes-agent/tools/mcp/events.py`

_Importance: 6 · Confidence: 1_
