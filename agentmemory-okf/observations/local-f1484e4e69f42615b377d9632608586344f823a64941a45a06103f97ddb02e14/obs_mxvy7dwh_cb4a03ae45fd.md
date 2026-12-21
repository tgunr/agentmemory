---
type: CommandRun
title: Inspected Hermes config for MCP_Local and standalone.mjs entries
description: execute_code ran terminal grep against ~/.hermes config files
resource: agentmemory://observation/obs_mxvy7dwh_cb4a03ae45fd
tags: ["MCP server configuration", "Hermes config.yaml", "terminal grep", "standalone.mjs agent memory", "commandrun"]
timestamp: 2026-12-20T14:35:30.209985+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 4
confidence: 1
---
# Summary

A terminal command was executed via execute_code to search Hermes configuration files for MCP_Local entries and standalone.mjs references. The results show MCP server configurations for docmost-mcp and zen-mcp-server in the develop profile, plus the agent memory standalone.mjs entry. This confirms the local MCP server setup and agent memory integration path used by the Hermes configuration.

## Facts
- grep -c 'MCP_Local' returned 3 matches in both ~/.hermes/config.yaml and ~/.hermes/profiles/develop/config.yaml
- Line 521 of develop config references /Users/davec/MCP_Local/docmost-mcp/build/index.js
- Lines 566-567 reference zen-mcp-server/server.py and its .zen_venv/bin/python command
- Line 452 references command: /Volumes/AI/agentmemory/dist/standalone.mjs
- Execution succeeded with exit_code 0, kernel duration 0.58s, total duration 1408ms

## Concepts
- MCP server configuration
- Hermes config.yaml
- terminal grep
- standalone.mjs agent memory

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/develop/config.yaml`
- `/Users/davec/MCP_Local/docmost-mcp/build/index.js`
- `/Users/davec/MCP_Local/zen-mcp-server/server.py`
- `/Volumes/AI/agentmemory/dist/standalone.mjs`

_Importance: 4 · Confidence: 1_
