---
type: file_write
title: Native MCP lazy schema caching reference
description: Wrote references/native-mcp.md for the hermes-agent skill
resource: agentmemory://observation/obs_mxmakm0q_32041ae06b69
tags: ["MCP client", "lazy tool-manifest caching", "schema cache fingerprinting", "MCP tool discovery", "gateway startup latency", "SEP-2549 tool-list TTL", "file_write"]
timestamp: 2026-12-13T20:24:00.890811+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 7
confidence: 1
---
# Summary

The skill_manage operation wrote references/native-mcp.md for the hermes-agent skill. The reference explains boot-time MCP tool discovery and how lazy schema-cache registration can reduce startup latency in large fleets. It is important because eager MCP discovery can dominate gateway startup and the decision depends on cache validity and server-advertised TTLs.

## Facts
- Hermes Agent has a built-in MCP client that connects to MCP servers at startup, discovers their tools, and exposes them as first-class agent tools without a bridge CLI.
- By default every configured MCP server is connected at gateway boot and its tool list is fetched serially per profile; a 7-profile fleet with about 100 enabled servers had about 105 s boot-to-ready with 2-24 s per-profile discovery.
- Setting lazy: true on an MCP server skips the live connect at boot, registers tool names from the schema cache, and connects on the server's first actual use.
- The per-profile schema cache is at $HERMES_HOME/cache/mcp_schema_cache.json, keyed by server name and stamped with a fingerprint of the server config; tools/mcp/schema.py::config_fingerprint is used to verify fingerprints.
- A server is truly lazy-eligible only when a cache entry exists, its fingerprint matches the current config, and it has no expired ttl_ms; changing mcp_servers config invalidates the entry and causes one eager reconnect before re-caching.
- Tool-list TTLs are honored from the server response (ttlMs, SEP-2549-style); short advertised TTLs such as about 0.1 h cause eager connection on every boot, and ttl_ms null never expires.
- Servers with no TTL or absent tool-list metadata, most stdio servers, are fully lazy and give the biggest boot win; do not zero ttl in the cache file because that defeats the staleness signal.
- Lazy behavior is per server per profile; profiled fleet configs are under ~/.hermes/profiles and default config is ~/.hermes/config.yaml.
- The first tool call against a lazily registered server pays the spawn/connect latency once.
- To audit a fleet, load ruamel.yaml and tools.mcp.schema.config_fingerprint, compare per-server fingerprints against each profile cache/mcp_schema_cache.json, and print age, TTL, and tool count; watch ~/.hermes/logs/agent.log for MCP tool discovery finished for profile lines.
- Avoid lazy mode when tools must exist from the first prompt of a fresh gateway with zero prior connections or when inventory changes so often that first-call spawn is wasteful; connect eagerly or move servers behind the HTTP side where connect is cheap.

## Concepts
- MCP client
- lazy tool-manifest caching
- schema cache fingerprinting
- MCP tool discovery
- gateway startup latency
- SEP-2549 tool-list TTL

## Files
- `references/native-mcp.md`

_Importance: 7 · Confidence: 1_
