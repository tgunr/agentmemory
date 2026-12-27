---
type: CommandRun
title: Inspected Hermes MCP server configuration
description: Ran Python snippet in ~/.hermes to dump config.yaml mcp_tools and mcp_servers plus cache/mcp_schema_cache.json
resource: agentmemory://observation/obs_mxz1zscn_622c1b5911a9
tags: ["MCP server configuration", "Hermes config.yaml", "mcp_servers", "environment variable secrets", "commandrun"]
timestamp: 2026-12-22T18:44:52.679131+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

The agent ran a Python inspection snippet in ~/.hermes to examine the Hermes MCP configuration. It confirmed plugins.mcp_tools is null and listed the root mcp_servers map, showing most servers are disabled with agentmemory and cloudflare among the enabled ones, and several servers using OAuth or environment variable references for credentials. This surfaces which MCP tools are active in the Hermes environment.

## Facts
- Command completed in 851 ms with status ok, no error
- plugins.mcp_tools in config.yaml is null
- root mcp_servers contains entries including agentmemory (enabled=true, lazy=true), apple-mcp (enabled=false, lazy=true), basic-memory (enabled=false), browser-tools (enabled=false), canva (oauth, enabled=false), cloudflare (oauth, enabled=true with tool exclusions), comfyui (enabled=false), docmost (enabled=false, env references DOCMOST_API_URL/DOCMOST_EMAIL/DOCMOST_PASSWORD), hugging_face (oauth, disabled), iMCP (disabled), paypal (oauth, disabled), puppeteer (disabled), redmine (lazy=true, env references REDMINE_API_KEY/REDMINE_URL), robinhood (oauth, disabled), stripe (oauth, disabled), zen (lazy=true, env references COMPOSE_PROJECT_NAME/CONVERSATION_TIMEOUT_HOURS/DEFAULT_MODEL/DEFAULT_THINK), NextCloud (url https://cloud.polymicro.net/apps/mcp/)
- Output was truncated; cache/mcp_schema_cache.json contents were being printed but truncated

## Concepts
- MCP server configuration
- Hermes config.yaml
- mcp_servers
- environment variable secrets

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/cache/mcp_schema_cache.json`

_Importance: 5 · Confidence: 1_
