---
type: CommandRun
title: Scanned Hermes MCP schema cache across seven profiles
description: Inspected cache/mcp_schema_cache.json to assess MCP server cache age, TTL, and tool counts
resource: agentmemory://observation/obs_mxmac3ll_06e26c47aa9e
tags: ["MCP schema cache", "TTL expiry", "cache staleness", "Python JSON inspection", "Hermes profiles", "commandrun"]
timestamp: 2026-12-13T20:17:23.769162+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

The command inventoried MCP server schema caches in the Hermes home directory across seven profile locations to gauge staleness and TTL configuration. Many caches lack TTL and carry extremely large age values, pointing to a possible stale-schema risk and timestamp bug. The truncated output leaves part of the profile scan incomplete.

## Facts
- A Python script iterated profiles '.', 'profiles/ai', 'profiles/cc', 'profiles/designer', 'profiles/ollama', 'profiles/systems', and 'profiles/worker' under /Users/davec/.hermes and read each cache/mcp_schema_cache.json.
- Output reported per MCP server: cache age in hours, TTL in hours or None, and number of registered tools.
- Root profile includes cloudflare with 3082 tools and 0.1h TTL at 0.0h age, comfyui with 96 tools, redmine with 90 tools, agentmemory with 54 tools, and mcp-router with 220 tools.
- Most listed servers had ttl=None, meaning no expiry was configured for their schema cache entries.
- Several entries had implausibly large ages such as 499220.3h (about 57 years) and 2794.0h, suggesting stale entries or a timestamp/unit calculation bug.
- profiles/ai showed context7 refreshed 0.5h ago with 1.0h TTL; profiles/cc showed docmost at 1071.8h and comfyui at 499220.3h.
- The tool output was truncated after profiles/cc, so designer, ollama, systems, and worker cache details were not captured.

## Concepts
- MCP schema cache
- TTL expiry
- cache staleness
- Python JSON inspection
- Hermes profiles

## Files
- `/Users/davec/.hermes/cache/mcp_schema_cache.json`
- `/Users/davec/.hermes/profiles/ai/cache/mcp_schema_cache.json`
- `/Users/davec/.hermes/profiles/cc/cache/mcp_schema_cache.json`

_Importance: 5 · Confidence: 1_
