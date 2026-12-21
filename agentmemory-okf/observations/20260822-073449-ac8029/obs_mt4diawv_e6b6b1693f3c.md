---
type: Search
title: Search .hermes YAML for memory/provider config matches
description: Found 50 matches, all in /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_mt4diawv_e6b6b1693f3c
tags: ["memory provider configuration", "agentmemory MCP server", "fallback providers", "YAML config search", "memory_char_limit", "MCP server config", "search"]
timestamp: 2026-08-22T12:47:31.515822+00:00
source: agentmemory
session_id: 20260822_073449_ac8029
importance: 5
confidence: 1
---
# Summary

The agent searched all YAML files in the .hermes config directory for memory- and provider-related settings to locate the active memory backend. All 50 matches were in config.yaml, confirming that memory is enabled (4096 char limit) using the agentmemory provider, exposed as an MCP server via a local standalone.mjs script, with basic-memory also configured. No honcho or hindsight references were found.

## Facts
- Search pattern "memory|provider|honcho|agentmemory|hindsight" over *.yaml under /Users/davec/.hermes returned total_count 50, all matches in /Users/davec/.hermes/config.yaml
- Top-level service provider is `nous` (line 4); a `providers:` block and `fallback_providers:` list exist (lines 6, 116-125) using kilocode and multiple openrouter entries
- Memory config section starts at line 507: memory_enabled: true, memory_char_limit: 4096, provider: agentmemory (line 514), plus an empty provider at line 518
- memory_notifications set to 'on' (line 387)
- MCP servers defined: agentmemory -> /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs (line 796-797); basic-memory -> /Users/davec/.local/bin/basic-memory (line 820-821)
- Other provider references: cloud_provider: browser-use (line 235), provider: apple-fm (lines 273, 306), provider: openai (lines 443, 492), provider_filter: [] (line 284), many provider: auto entries (lines 300, 313-367)
- container_memory: 5120 (line 203); tool/allowlist entries include `memory` (lines 959, 994) and provider plugin names like alibaba-coding-plan-provider, anthropic-provider, bedrock-provider, copilot-provider, deepseek-provider, gemini-provider
- No matches for honcho or hindsight appeared in the search results

## Concepts
- memory provider configuration
- agentmemory MCP server
- fallback providers
- YAML config search
- memory_char_limit
- MCP server config

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`
- `/Users/davec/.local/bin/basic-memory`

_Importance: 5 · Confidence: 1_
