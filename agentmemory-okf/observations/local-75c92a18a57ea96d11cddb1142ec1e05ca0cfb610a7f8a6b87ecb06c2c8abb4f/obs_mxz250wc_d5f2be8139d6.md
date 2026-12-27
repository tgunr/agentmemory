---
type: CommandRun
title: Inspect MCP server config and schema cache tool counts
description: Ran from ~/.hermes, parsed config.yaml and mcp_schema_cache.json
resource: agentmemory://observation/obs_mxz250wc_d5f2be8139d6
tags: ["MCP server configuration", "schema cache", "tool discovery", "YAML config parsing", "~/.hermes", "commandrun"]
timestamp: 2026-12-22T18:48:57.036869+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

The agent inspected the MCP server configuration in ~/.hermes/config.yaml and the schema cache JSON to determine enabled servers and their tool counts. Three servers are enabled (agentmemory, cloudflare, ollama-router), with cloudflare exposing the most tools (3082, 33 excluded) and ollama-router the fewest (2). The command was flagged for script execution via heredoc but auto-approved under a saved 'always' approval rule.

## Facts
- Command ran in ~/.hermes, duration 801ms, exit code 0, no error
- config.yaml lists 19 MCP servers under mcp_servers
- Enabled servers: agentmemory (lazy=True, excluded=0, auth=None), cloudflare (lazy=True, excluded=33, auth=oauth), ollama-router (lazy=None, excluded=0, auth=None)
- None-enabled servers: docmost, redmine, zen
- Schema cache tool counts: agentmemory 54, cloudflare 3082, docmost 11, redmine 90, zen 18, ollama-router 2
- cloudflare has 33 excluded tools and the largest tool surface at 3082
- Command was flagged for heredoc script execution and auto-approved via a saved 'always' approval rule

## Concepts
- MCP server configuration
- schema cache
- tool discovery
- YAML config parsing
- ~/.hermes

## Files
- `~/.hermes/config.yaml`
- `/home/davec/.hermes/cache/mcp_schema_cache.json`

_Importance: 5 · Confidence: 1_
