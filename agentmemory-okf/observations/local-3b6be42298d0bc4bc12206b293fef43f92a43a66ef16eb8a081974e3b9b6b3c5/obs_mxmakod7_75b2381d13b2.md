---
type: FileRead
title: Hermes Agent lazy MCP schema caching
description: Skill reference covering boot-time MCP tool discovery and avoiding it with lazy loading
resource: agentmemory://observation/obs_mxmakod7_75b2381d13b2
tags: ["MCP client", "lazy tool discovery", "MCP schema cache", "tool-list TTL", "gateway startup optimization", "fileread"]
timestamp: 2026-12-13T20:24:03.931407+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 7
confidence: 1
---
# Summary

The reference explains why MCP tool discovery dominates Hermes Agent gateway startup in large profiled fleets and how lazy server registration can reduce boot cost. It details schema-cache eligibility, TTL constraints, configuration invalidation, and audit steps for deciding which MCP servers can be safely lazy.

## Facts
- Hermes Agent has a built-in MCP client that connects to MCP servers at startup, discovers tools, and exposes them as first-class agent tools without a bridge CLI.
- By default every configured MCP server is connected at gateway boot and tools/list is fetched serially per profile; a multiplexed fleet with 7 profiles and about 100 enabled servers observed roughly 105 s boot-to-ready, with per-profile discovery of 2-24 s each.
- Setting lazy: true on an MCP server skips the live boot connect; tool names are registered from a schema cache at HERMES_HOME/cache/mcp_schema_cache.json keyed by server name and stamped with a server-config fingerprint, and the real connection happens on the server's first actual use.
- Lazy behavior is per server per profile; profiled fleet configs are under ~/.hermes/profiles/ and the default config is ~/.hermes/config.yaml.
- A server is truly lazy-eligible only when a cache entry exists, the current config fingerprint matches via tools/mcp/schema.py::config_fingerprint, and no ttl_ms has expired; tool-list TTLs from the server tools/list response are honored in SEP-2549 style.
- Servers advertising a short TTL, such as about 0.1 h, will eagerly connect on every boot no matter what; ttl_ms null entries never expire. Changing mcp_servers config invalidates the cache entry, causing one eager reconnect on the next boot then re-caching.
- Do not zero cached TTL to force laziness; that defeats the staleness signal the TTL exists for. Most stdio servers with no TTL or absent tools/list metadata go fully lazy and give the biggest boot win.
- The first tool call against a lazily registered server pays spawn and connect latency once.
- To audit a fleet, load ruamel.yaml and tools.mcp.schema.config_fingerprint, compare per-server fingerprints against each profile cache/mcp_schema_cache.json, and print age, TTL, and tool count per server; watch ~/.hermes/logs/agent.log for MCP tool discovery finished for profile lines.
- Avoid lazy mode for servers whose tools must exist from the very first prompt of a fresh gateway with zero prior connections or whose inventory changes so often that first-call spawn is wasteful; connect those eagerly or move them behind an HTTP side where connect is cheap.

## Concepts
- MCP client
- lazy tool discovery
- MCP schema cache
- tool-list TTL
- gateway startup optimization

## Files
- `references/native-mcp.md`

_Importance: 7 · Confidence: 1_
