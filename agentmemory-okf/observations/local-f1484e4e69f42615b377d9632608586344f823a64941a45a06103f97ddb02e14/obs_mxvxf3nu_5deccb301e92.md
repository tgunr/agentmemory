---
type: CommandRun
title: Inspected Hermes develop profile MCP config for agentmemory
description: Ran grep on ~/.hermes/profiles/develop/config.yaml via hermes_tools terminal
resource: agentmemory://observation/obs_mxvxf3nu_5deccb301e92
tags: ["MCP server configuration", "Hermes config.yaml", "agentmemory", "commandrun"]
timestamp: 2026-12-20T14:13:30.569192+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

Executed a Python snippet using hermes_tools terminal to grep the Hermes develop profile config for mcp_servers and agentmemory references. The output shows agentmemory is configured as an MCP server but is currently disabled, with its standalone.mjs command path and environment variables defined, and it is also referenced as a provider elsewhere in the config.

## Facts
- Config file exists at /Users/davec/.hermes/profiles/develop/config.yaml (30600 bytes, mode -rw-------)
- mcp_servers section starts at line 450; agentmemory entry at lines 451-457
- agentmemory command: /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs
- agentmemory enabled: false; lazy: true
- agentmemory env: AGENTMEMORY_SECRET from env var, AGENTMEMORY_URL: http://10.1.2.1:3111
- agentmemory also referenced as provider at line 595 and in list entries at lines 806-807

## Concepts
- MCP server configuration
- Hermes config.yaml
- agentmemory

## Files
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 5 · Confidence: 1_
