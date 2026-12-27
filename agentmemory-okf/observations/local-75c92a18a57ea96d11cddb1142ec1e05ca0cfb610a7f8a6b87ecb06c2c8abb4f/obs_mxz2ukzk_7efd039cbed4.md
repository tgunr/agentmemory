---
type: CommandRun
title: Checked MCP server enablement across Hermes profiles
description: All profiles disable zen and ollama-router; redmine/docmost vary; multiple MCP processes running
resource: agentmemory://observation/obs_mxz2ukzk_7efd039cbed4
tags: ["Hermes profiles", "MCP server configuration", "process inventory", "commandrun"]
timestamp: 2026-12-22T19:08:49.472832+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 4
confidence: 1
---
# Summary

The command audited MCP server enablement in four Hermes profiles plus the root config. Zen and ollama-router are disabled everywhere, while redmine is enabled in systems, ctc, and free but not default. The process inventory shows several long-running MCP-related Node and Python processes plus local socat listeners.

## Facts
- default profile has 3 enabled MCP servers: agentmemory, cloudflare, docmost; zen, redmine, and ollama-router are disabled.
- systems profile has 13 enabled MCP servers, including redmine and docmost; zen and ollama-router are disabled.
- ctc profile has 8 enabled MCP servers, including redmine and docmost; zen and ollama-router are disabled.
- free profile has 7 enabled MCP servers, including redmine and docmost; zen and ollama-router are disabled.
- Root config mirrors default with agentmemory, cloudflare, and docmost enabled.
- Running processes include multiple docmost-mcp and agentmemory instances, basic-memory, and socat listeners on 127.0.0.1:9701 and 127.0.0.1:9703.

## Concepts
- Hermes profiles
- MCP server configuration
- process inventory

## Files
- `/home/davec/.hermes/config.yaml`
- `/home/davec/.hermes/profiles/default/config.yaml`
- `/home/davec/.hermes/profiles/systems/config.yaml`
- `/home/davec/.hermes/profiles/ctc/config.yaml`
- `/home/davec/.hermes/profiles/free/config.yaml`

_Importance: 4 · Confidence: 1_
