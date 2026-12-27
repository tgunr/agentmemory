---
type: CommandRun
title: Hermes CLI log inspection reveals MCP and plugin registration
description: Searched ~/.hermes/logs/agent.log for 13:06-13:07 entries matching mcp/register
resource: agentmemory://observation/obs_mxz2ulfj_de9bae1f9cc2
tags: ["MCP server registration", "Hermes CLI plugins", "web provider", "MCP protocol fallback", "commandrun"]
timestamp: 2026-12-22T19:08:50.047136+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A terminal command inspected Hermes CLI agent logs to verify plugin and MCP server registration during the 13:06-13:07 window. The output confirms multiple web providers loaded successfully and the docmost MCP server was registered with 11 tools after an initial protocol fallback. This matters for understanding the agent's current tool capabilities and MCP connectivity state.

## Facts
- Command ran in ~/.hermes directory, grepping logs/agent.log for timestamps 13:06 and 13:07 containing "mcp" or "register"
- 8 web provider plugins registered: keenable, openai-native, parallel, perplexity, searxng, tavily, xai, wsp
- 1 terminal environment provider registered: cua (cua-spaces)
- MCP server 'docmost' fell back to legacy initialize after server/discover was rejected (Method not found) under protocol=auto
- MCP server 'docmost' (stdio) registered 11 tools: get_workspace, list_spaces, list_groups, list_pages, get_page, create_page, update_page, move_page, delete_page, delete_pages, search
- MCP servers reconciled with config (default): removed=[], added=['docmost']

## Concepts
- MCP server registration
- Hermes CLI plugins
- web provider
- MCP protocol fallback

## Files
- `~/.hermes/logs/agent.log`

_Importance: 5 · Confidence: 1_
